
## Think about the Design   
Assuming the design of a framework that generates some data and it requires a module 
for representing these data in a GUI. In general, we just introduce an interface for outputting these data, for example:   
```cpp
struct data { std::string url; }; 

class uiface 
{ public: 
    virtual ~uiface() = 0; 
    virtual void create_ui_element(const data&) = 0; 
}; 

uiface::~uiface(){} 

class framework 
{ 
    uiface            *uiface_{}; 
    std::vector<data>  cont_; 

public: 
    framework()
    { 
        data dat; 
        dat.url = "http://nanapro.org/"; 
        cont_.push_back(dat); 

        dat.url = "nanaproject.wordpress.com"; 
        cont_.push_back(dat); 
    } 
    void set(uiface * uif) { uiface_ = uif; } 
    void work() 
    { 
        if(uiface_) 
          for(auto & ui_el : cont_ ) 
              uiface_->create_ui_element(ui_el); 
    } 
}; 
```  

Now we need a GUI that will create some buttons for representing the data. When a button 
is clicked, it outputs the data that the button represents. Let’s define a GUI for that requirement.

```cpp
namespace ui 
{ 
    using namespace nana; 

    class bar : public form, public uiface 
    { 
        using btn_pair = std::pair<std::shared_ptr<button>, data> ; 

        place plc_{*this}; 
        std::vector<btn_pair> ui_el_; 
     
     public: 
        bar() {  plc_.div("<vertical abc gap=3>");} 

      private: 
               //Now we implement the virtual function declared by uiface 
        void create_ui_element(const data& dat) override
        { 
            btn_pair p{ std::make_shared<button>(*this) , dat} ; 

                          //Make the click event 
            p.first->events().click(  [&](const arg_mouse& ei){_m_click( ei);} ); 
            p.first->caption(nana::string(charset(dat.url))) ; 
  
            plc_["abc"]<< *(p.first); 
            plc_.collocate();

            ui_el_.push_back(p); 
        } 
        void _m_click(const arg_mouse& ei) 
        { 
            //Check which button is clicked 
            for(btn_pair &bp : ui_el_) 
            { if(bp.first->handle() == ei.window_handle) 
              {     //Show data bp.second; 
                std::cout<<"open "<<bp.second.url<<std::endl; 
                break; 
              } 
            } 
        } 

    }; 
} 

```
The implementing of the GUI is done. Let's make the framework work.  
```cpp
#include <nana/gui/wvl.hpp> 
#include <nana/gui/widgets/button.hpp> 
#include <nana/gui/layout.hpp> 
#include <iostream> 
	//include definition of framework... 
int main() 
{ 
	ui::bar bar; 
	bar.show(); 
	framework fw; 
	fw.set(&bar); 
	fw.work(); 
	nana::exec(); 
} 

```
	
Run the program. Refer to figure 2.2, when we click a button, the program would output the data that is represented by the button. 

![Figure 2.2 Design of a framework] (https://github.com/qPCR4vir/nana-docs/blob/master/source/framework.jpg)
 
Let's rethink the implementation of the class `bar`. It is a bit complicated, because a check of 
which button is clicked is needed. In fact, we can reduce the complexity of the previous design 
by employing function object. Think about the following implementation.  
```cpp
    class bar : public form, public uiface 
    { 
        struct command 
        {  data dat; 
           command(const data& d): dat(d) {} 
            void operator()() { std::cout<<"open "<<dat.url<<std::endl; } 
        }; 

        place  plc_{*this}; 
        std::vector<std::shared_ptr<button>> ui_el_; 

     public: 
        bar() {  plc_.div("<vertical abc gap=3>");} 

      private: 
               //Now we implement the virtual function declared by uiface 
        void create_ui_element(const data& dat) override
        { 
            auto p= std::make_shared<button>(*this) ; 

                          //Make the click event 
            p->events().click(  command(dat) ); 
            p->caption(nana::string(charset(dat.url))) ; 

            plc_["abc"]<< *p; 
            plc_.collocate();

            ui_el_.push_back(p); 
        } 
    }; 
```

As you see it, the new implementation is more convenient. The check of which button is clicked 
and the pair structure are removed. In C++11, the standard library provides a `bind` function. 
Generating a function object by using `std::bind()` instead of giving a explicit definition of 
a class that used for a function. Let's remove the definition of struct `bar::command` and reimplement 
the `create_ui_element()`.  
```cpp
        void create_ui_element(const data& dat) override
        { 
            auto p= std::make_shared<button>(*this, nana::string(charset(dat.url)) ) ; 

		     //Make the click event 
	    using fun = std::function<void()>; 
            p->events().click( fun (std::bind( &bar::_m_click, this, dat) )); 
            plc_["abc"]<< *p; 
            plc_.collocate(); 
            ui_el_.push_back(p); 
	} 
```

The member function `_m_click()` is tiny. We can remove it with a lambda expression. 

The main idea of this section is binding the execution context at some place in code 
and retaining the context for future use. As the above code shown, we bind the data with a 
function object, and when the function object is called, we could easily refer to the data. 
By using the reasonable technical idioms, we can make the code more slighter, more expressive, 
the benefits are: flexible application, less comment and easy maintenance. 


## The tabstop in Nana.GUI 

A tabstop is used for switching the keyboard focus between two widgets by pressing the Tab. Nana.GUI defines 3 states for tabstop.

Every Nana.GUI window defaultly does not take care about the tabstop, but when implement a widget, programmers must pay attention to the tabstop. If a widget owns the tabstop, the widget would catch the keyboard focus when the Tab key is pressed. If a widget is eating-tab, the widget can deal with the tab in the key_char event, and the focus could not change. A textbox is eating-tab. If a widget does not take care about the tabstop, it will ignore the message.

There are two functions about the tabstop defined in nana::API. tabstop is used for setting a widget owns a tabstop, eat_tabstop is used for setting a widget as eating tabstop. A widget can be set both tabstop and eat_tabstop . For example, for a textbox that has been set both tabstop and eat_tabstop, if the textbox is not focused, a user can press the Tab key to switch the focus on it, and when the user press a Tab key again, a Tab character is inputted into the textbox and the focus is not changed.

### See also:
 + [An application of Clone Method to Nana C++ Library](http://nanaproject.wordpress.com/2011/03/20/clone_method/) (March 20, 2011 )
 + [An introduction to the image processing interfaces from release of 0.2.2](http://nanaproject.wordpress.com/2012/04/17/an-introduction-to-the-image-processing-interfaces-from-release-of-0-2-2/) (April 17, 2012)
 + [Blending Images](http://nanaproject.wordpress.com/2012/02/22/blending-images/) (February 22, 2012)
  + [Implement a widget](https://github.com/qPCR4vir/nana-docs/wiki/Implement-a-widget)
  + [Prevent GUI blocking](https://github.com/qPCR4vir/nana-docs/wiki/Prevent-GUI-blocking)
  + [Enable png](https://github.com/qPCR4vir/nana-docs/wiki/Enable-the-PNG-support)
 + [The tabstop in Nana.GUI](https://github.com/qPCR4vir/nana-docs/wiki/Advanced-topics#the-tabstop-in-nanagui)

See also:
 
#### + [Creating forms](https://github.com/qPCR4vir/nana-docs/wiki/Creating-forms)
#### + [Events](https://github.com/qPCR4vir/nana-docs/wiki/Event-Handling)
#### + [Message box](https://github.com/qPCR4vir/nana-docs/wiki/Message-box)
 + [Introduction to The Support of Bidirectional Language](https://nanaproject.wordpress.com/2012/06/18/introduce-to-the-support-of-bidirectional-language/) (June 18, 2012)
 + [Nana Tutorial: Creating A GUI Calculator ](https://sourceforge.net/p/nanapro/blog/2013/03/nana-tutorial-creating-a-gui-calculator/) (2013-03-03 ) 
 + [The FreeMe](http://nanapro.sourceforge.net/help/tutorials/thefreeme.htm)
 + Demo of Nana C++ Library
 + See the examples in this documentation.


## Examples

This chapter shows how to create an small graphical user interface (GUI) application with Nana C++ Library. 

#### Hello Nana  

Let's start with a simple program, we will study it line by line. 
```cpp
	1 #include <nana/gui/wvl.hpp> 
	2 #include <nana/gui/widgets/label.hpp> 
	3 int main() 
	4 { 
	5 	nana::form form; 
	6 	nana::label label(form, nana::rectangle(0, 0, 100, 20)); 
	7 	label.caption(STR("Hello Nana")); 
	8 	form.show(); 
	9 	nana::exec(); 
	10 } 
```
Lines 1 and 2 include the definitions of class `form` and class `label` in namespace `nana`. 
Every GUI application written with Nana C++ Library must include the header file `nana/gui/wvl.hpp`. 

Line 5 defines a `nana::form object`. It is a window used for placing a label widget in this example. 

Line 6 defines a `nana::label` object to display a text string. The label object is created in the form. A widget is a visual element in the user interface. 

Line 7 sets the caption of the label object. Every widget has a caption for displaying a title. In this line, there is a string within a macro named `STR`, 
this macro is a literal string wrapper used to easy switch the application between UNICODE and ASCII version. 

Line 8 makes the form visible. 

Line 9 passes the control of the application to Nana. At this point, the program enters the event loop for waiting for
and receiving a user action, such as mouse move, mouse click and keyboard press. The function `nana::exec` blocks till
`form` is destroyed, and what the example demonstrate is that the program exits when a user closes the window. 

![Figure 1.1 Hello Nana](https://github.com/qPCR4vir/nana-docs/blob/master/source/HelloNana.jpg)

Now, you can run the program on your own machine. But firstly you should have Nana C++ Library 
installed in your system. A method to install is explained in [Installation Library Documentation](http://nanapro.org/en-us/help/instl_lib_doc.htm) 
in Nana Programmer`s Guide. 

#### Making An Event  
The second example shows how to respond a user action. To receive a user action, an event 
handler should be registered to a widget. Nana waits for a user action and invokes the event 
handler of the corresponding event. The example application consists of a button that the user can click to quit. 
```cpp
	#include <nana/gui/wvl.hpp> 
	#include <nana/gui/widgets/button.hpp> 
	int main() 
	{ 
		using namespace nana; 
		form fm; 
		button btn(fm, 0, 0, 100, 20); 
		btn.caption(STR("Quit")); 
		btn.events().click(API::exit); 
		fm.show(); 
		exec(); 
	} 
```
This source code is similar to Hello Nana, except that we are using a button instead of a label, and 
we are making an event to respond a user click. Every widget class has a set of methods to make events, 
they are named "events()". The parameter of the member function is an 
event handler. As above code shown, we make the `API::exit()` as an event handler for the button's click event. 
The `exit()` function is an API in Nana C++ Library. It closes all windows in current GUI thread and terminates 
the event loop. It will be called when the user clicks the button. 

![Figure 1.2 Event Example](https://github.com/qPCR4vir/nana-docs/blob/master/source/Quit.jpg)
 

## Function Objects  

This chapter shows two basic concepts: function object and lambdas. Function object is a requirement to understand Nana C++ Library. 

A Function Object, or Functor (the two terms are synonymous) is simply any object that can be called as 
if it is a function. More generally, it is an object of a class that defines a function call `operator()`. 

The function object is an impressive technology. A function object is a more general concept than a function 
because a function object can have state that persist across several calls and can be initialized and examined 
from outside the object, unlike a static local variable. For example: 
```cpp
	class sum 
	{ public: 
		sum() : i_(0) {} 
		operator int() const volatile { return i_; } 
					   //this makes the objects of this class can be used like a function. 
		void operator()(int x) volatile { i_ += x; } 
	  private: 
		int i_; 
	}; 

	void foo(const std::vector<int>& v) 
	{ 			//gather the sum of all elements. 
	   std::cout<<std::for_each(v.begin(), v.end(), sum())<<std::endl; 
	} 
```
`std::for_each()` returns a copy of the object `sum`, and we are able to retrieve the state or result. 
On the basis of the feature that function objects retain its own state, it is easy used for concurrency 
process, and it is extensively used for providing flexibility in the library implementation. 

Nana C++ Library uses a large number of function objects to make the framework work. 
To make the framework flexible enough, Nana C++ Library uses the general `std::function` class template. 

By using the functor class template, we are able to make Nana C++ Library get rid of types that involved. For example: 
```cpp
    #include <nana/gui/wvl.hpp> 
    #include <iostream> 
    void foo() 
    { 
        //std::system("cls"); 
        std::cout<<"foo"<<std::endl; 
    } 
    int bar() 
    { 
        //std::system("cls"); 
        std::cout<<"bar"<<std::endl; 
        return 1;
    } 
    void foo_with_eventinfo(const nana::arg_mouse& ei) 
    { 
      std::cout << "foo_with_eventinfo, mouse pos = ("
       << ei.pos.x  << ", "  <<  ei.pos.y  << ")" << std::endl; 
    } 
    class click_stat 
    { public: 
        click_stat(): n_(0), id(++glob_id) { } 
        click_stat(const click_stat&o):n_(o.n_), id(++glob_id) {} ; 

        void respond   ()   { std::cout<<"click_stat     "<<id<< " = "<<++n_<<std::endl; } 
        int  respond_I ()   { std::cout<<"click_stat int "<<id<< " = "<<++n_<<std::endl; return 1;} 
        void respond_ei(const nana::arg_mouse& ei) 
        { 
             std::cout << "click_state "<<id<< " width eventinfo = " << ++n_ 
            << ", mouse pos = ("  <<ei.pos.x<<", "<<ei.pos.y<<")"
            << std::endl; 
        } 
     private: 
        //click_stat(const click_stat&) ; 
       int n_;
       const int id; 
       static int glob_id ;
    }; 
    int click_stat::glob_id{0};

    int main() 
    { 
        using namespace nana; 
        using fun_t            = std::function<void(      void      )>  ; 
        using fun_with_param_t = std::function<void(const arg_mouse&)>  ; 

        form        fm; 
        click_stat  cs; 
    
        fm.events().click(foo); 
        fun_t       f=foo; 
        fm.events().click(f); 
        fm.events().click(bar); 

        fm.events().click(foo_with_eventinfo); 
        fun_with_param_t fp(foo_with_eventinfo); 
        fm.events().click(fp); 

        fm.events().click( [&cs](){cs.respond();}                  ); 
        f= std::bind( &click_stat::respond, cs); 
        fm.events().click(  f                                      ); 
        fm.events().click( std::bind( &click_stat::respond  , &cs) ); 
        fm.events().click( [& ](){cs.respond();}                   ); 
        //fm.events().click( std::bind( &click_stat::respond_I, &cs) ); 
        fm.events().click( [& ](){cs.respond_I();}                   ); 


        fp= std::bind( &click_stat::respond_ei, &cs , std::placeholders::_1 ); 
        fm.events().click(   fp                                                            ); 
        fm.events().click( [&](const arg_mouse&ma){cs.respond_ei(ma);}                     ); 
        fm.events().click( std::bind( &click_stat::respond_ei, cs, std::placeholders::_1)  ); 

        fm.show(); 
        exec(); 
    } 
```cpp
There are four different types of event handlers that can be processed. It is flexible and reduce the complexity of study and use. 

![Figure 2.1 Various methods to make events to respond click.] (https://github.com/qPCR4vir/nana-docs/blob/master/source/make_event.jpg)

In the previous example, we illustrated the use of std::function and the flexibility of using a 
function object. Practically, creating a functor object is not required. Using these 
functions this way instead of creating a functor: ?????

	int main() 
	{ 
		using namespace nana; 
		form fm; 
		click_stat cs; 

		fm.events().click( foo                                      ); 
		fm.events().click( std::bind( &click_stat::respond,    &cs) ); 
		fm.events().click( foo_with_eventinfo                       ); 
		fm.events().click( std::bind( &click_stat::respond_ei, &cs) ); 

		fm.show(); 
		exec(); 
	} 
#### Predefined Function Objects (deprecated - ?)

Nana C++ Library includes many different predefined function objects. Using these 
function objects together with function templates increases the expressive power of 
the library as well as making the resulting code much more efficient. For example, if
a C++ program wants to close the form when the form is being clicked. 

	form.events().click(destroy(form)); 

Please include <nana/gui/functional.hpp> before using these function objects. 

	class destroy 
	{ public: 
		destroy(nana::window wd); 
		void operator()() const; 
	}; 

Destroy the window. 

	class hide 
	{ public: 
		hide(nana::window wd); 
		void operator()() const; 
	}; 

Hide the window.

	class show 
	{ public: 
		show(nana::window wd); 
		void operator()() const; 
	}; 

Show the window. 

#### The Lambda Expression 

A lambda expression is a mechanism for specifying a function object. The lambda 
is a new feature that introduced into C++ language recently, the primary use for a 
lambda is to specify a simple action to be performed by some functions. For example: 

	#include <nana/gui/wvl.hpp> 
	#include <iostream> 
	int main() 
	{ 
		nana::form form; 
		form.events().click( 
			[]{ std::cout<<"form is clicked"<<std::endl; } 
			); 
		form.show(); 
		nana::exec(); 
	} 

The argument `[]{ std::cout<<"form is clicked"<<std::endl; }` is a "lambda" 
(or "lambda function" or "lambda expression") in C++ language(C++11). A lambda starts with plain `[]`,
and compound-state block `{}` defines a function body. In fact, A lambda defines an anonymous 
function object, and therefore a lambda could be invoked through a function-call syntax. 

	[]{ std::cout<<"hello, Nana"<<std::endl; }(); 

The use of lambda is creating an anonymous function object and so the arguments should be specified. For example: 

	form.events().click( 
			[](const nana::arg_mouse& ei) 
			{ std::cout<<"mouse pos=("<<ei.pos.x<<", "<<ei.pos.y <<std::endl;} 
		); 

The lambda-declarator `()` is used like a parameter-list. Let's stop the introduction to the lambda, if you want more details of lambda, please refer to other C++ books. 


\section icon Window Icon
There are two interfaces to set an icon for a window which is a root_widget, such as form 
and nested_form, thay are defined in namespace nana::API.

\code
	void window_icon_default(const nana::paint::image&);
	void window_icon(nana::window, const nana::paint::image&);
\endcode

window_icon_default() sets a default icon, and after calling it, all windows will set 
the default icon automatically while they are creating.
Although the Nana C++ Library is aimed for cross-platform, there is a distinction in Nana 
between Windows and Linux(X11). The icon of a window only could be an ICON file in Windows. 
If cross-platform is desired, the code should be treated differently.

\code
	using namespace nana;
	form fm;
	#if defined(NANA_WINDOWS)
	API::window_icon(fm, nana::paint::image(STR("icon.ico")));
	#else
	API::window_icon(fm, nana::paint::image(STR("icon.bmp")));
	#endif
\endcode

Under Windows, the icon of window is the icon of exe file usually, the icon file is 
stored in the exe file as a resouce. To set the icon resouce for the window, we just 
open the exe with class image in this way.

	API::window_icon_default(nana::paint::image(STR("program.exe")));

or

	API::window_icon(a_form_object, nana::paint::image(STR("program.exe")));

Posted in Nana C++ Library | Tags: c++, Cross-platform, gui, nana



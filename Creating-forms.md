This chapter will teach you how to create a window using Nana C++ Library. 
A window is a visual element in the operation system or window environment. 
A `form` is a window that like a container can contain other widgets, such as `button`, 
`textbox` and `listbox`. Every GUI program created with the Nana C++ Library need to create one 
`form` at least, as in the examples in [Getting Started](https://github.com/qPCR4vir/nana-docs/wiki/Getting-Started). Many forms are created by creating an instance of `form`. 
This way of creating a form is easy, but it will make your program complicated if you want to create a bit larger program.
 
##### Defining a form through Derivation  
Nana C++ Library is implemented using Object-oriented methods. We can define our own form by deriving from `nana::form`. 

Our first example is a [Monty Hall Problem](https://github.com/qPCR4vir/nana-demo/blob/master/Examples/MontiHall.cpp). This is a game that tests you whether change your choice after you picked a door to win a new Car. 

![Figure.  The Monty Hall Problem.](https://github.com/qPCR4vir/nana-docs/blob/master/source/MontyHall.jpg) 

Let's start creating this application. First we are going to design the architecture of the application. 
As we saw in figure 3.1, the application needs a `form`, a `label` and three `button`s. 
```cpp
 1 #include <nana/gui/wvl.hpp> 
 2 #include <nana/gui/widgets/label.hpp> 
 3 #include <nana/gui/widgets/button.hpp> 
 4 #include <nana/system/platform.hpp> 
 5 class monty_hall 
 6       : public nana::form 
 7 { 
 8     enum state_t{state_begin, state_picked, state_over}; 
 9   public: 
10    monty_hall(); 
11  private: 
12    void _m_pick_door  (const nana::arg_click& ei); 
13    void _m_play       (int door); 
14    void _m_remove_door(int exclude); 
15  private: 
16    state_t    state_; 
17    int        door_has_car_; 
18    nana::label  label_; 
19    nana::button door_[3]; 
20 }; 
21 int main() 
22 { 
23    monty_hall mh; 
24    mh.show(); 
25    nana::exec(); 
26 } 
```  
Lines 1 to 4 include the headers that are required by this application. 
The `wvl.hpp` provides the basis of Nana C++ Library that all GUI program required. `label.hpp` 
and `button.hpp` include the definitions of `label` and `button`, and we will specify the door which 
has the new Car randomly by using `timestamp()`- `platform.hpp` provides the `timestamp()` function. 

Lines 5 to 20 define the class `monty_hall`. `monty_hall` is derived from `nana::form`, 
in another word, class `monty_hall` is defined as a `form` and we will put all handlers in this 
class scope to keep the program clear. 

Line 8 defines a state type that contains three states. `state_begin` is a state that indicates 
the first pick, `state_picked` indicates the second pick, and `state_over` indicates the result. 

Line 10 declares a default constructor. It will initialize the widgets and set the initial state. 

Line 12 declares a private member function to respond the user action on buttons. 

Line 13 and 14 declare two private member functions which handle the game logic. We will define them later.
 
Lines 16 to 19 define the data members including label and buttons. The integer member `door_has_car_` indicates the number of the door which has a car behind it.
 
Lines 21 to 26 define the `main` function; an object of class `monty_hall` is defined, sets the form visible and enters the event loop.
 
Let's implement the default constructor and three private member functions. 
```cpp  
27 monty_hall() 
28        : nana::form( nana::API::make_center(400, 150), 
29                      appear::decorate<appear::taskbar>() ) 
30         ,state_(state_begin) 
31 { 
32    this->caption("The Monty Hall Problem"); 
33    std::string text = "Hi, I am the host, you are on a Game Show:\n"
34                        "You are given the choice of one of tree Doors.\n"
35                        "One door has a new Car behind it and the other two: Goats.\n" 
36                        "Now pick a door to win the Car."; 
37 
38    label_.create(*this, nana::rectangle(0,0,400, 100)); 
39    label_.caption(text); 
40 
41    std::string door_name[3] = 
42                           {"Door No.&1", "Door No.&2", "Door No.&3"}; 
43    for(int i = 0; i < 3; ++i) 
44    { 
45      door_[i].create(*this, nana::rectangle(50 + 110 * i, 110, 100, 24)); 
46      door_[i].caption(door_name[i]); 
47      door_[i].events().click([this](const nana::arg_click& ei){this->_m_pick_door(ei);}); 
49    } 
50 } 
```  
Line 28 and 29 initialize the base class of `monty_hall`. `make_center()` is a function that returns 
a `rectangle` that specifies an area in the center of screen with size of `400 X 150`. The typedef name 
appear is used for the abstraction of form appearance. The `appear::decorate` defines the form with caption 
bar, border, a close button and displaying in taskbar. 

Line 30 initializes the initial state. 

Line 32 sets the caption of form. 

Lines 33 to 36 define a text that describes the game information. 

Line 38 and 39 create a label widget and set the caption of label. The label will display the text which is defined in line 33. 

Line 41 and 42 define a string array which contains the names of three doors. 

Lines 43 to 48 create the buttons in a loop, and set the caption, make a click event for three buttons. 
```cpp
51 void _m_pick_door(const nana::arg_click & ei) 
52 { 
53 	int index = 0; 
54 	for(; index < 3; ++index) 
55 	{ 
56 		if(door_[index] == ei.window_handle) 
57 		   break; 
58 	} 
59 	_m_play(index); 
   } 
```  
On line 51, the member function has a parameter, `arg_click` that contains the event 
information, such as which widget the event is taking place. We need the information to 
determinate which button is clicked, because the event handler of the three buttons is one 
and the same.  
Lines 53 to 59 find the index of the button which is clicked. The button which is click is specified by `ei.window_handle`. `_m_play()` handles the logic of game.  
```cpp
60 void _m_play(int door) 
61 { 
62    switch(state_) 
63    { 
64       case state_begin: 
65                      door_has_car_ = (nana::system::timestamp() / 1000) % 3; 
66                      _m_remove_door(door); 
67                      state_ = state_picked; 
68                 break; 
69       case state_picked: 
70                      label_.caption(door_has_car_ == door ? 
71                                        "Yes, you win the new Car!!" : "Sign, you are lost!"); 
72                      state_ = state_over; 
73                 break; 
      } 
   } 
```  
Line 60 defines the `_m_play()` to handle the logic of this game, it contains a parameter to indicate 
the number of the door picked. There are two states we would handle, `state_begin` indicates the 
first pick, and now, program should put the car behind a door randomly, use the `timestamp()` function 
to retrieve the number of milliseconds that have elapsed since system was started, we use the number 
to implement randomization, and find the remainder of division of the number by 3 through the modulus 
operation, the last result is the door number which is large or equal to `0` and less than `3`. `_m_remove_door()` 
is used for removing a door excluding the car behind it and the door that is picked. 

Line 67 is setting the next state. 

Line 69 is start of handling the state that gamer plays the second pick. 

Line 70 and 71 test the number of door whether is the door which the car behind it, and set the caption of label by result. 

Line 72 sets the final state. 

In fact, in the lines from 51 to 59, the member function `_m_pick_door()` can be removed by using 
`std::bind()`, refer to section [Think about the Design](https://github.com/qPCR4vir/nana-docs/wiki/Advanced-topics). By using `std::bind()`, we can bind the the index of door to the `_m_play()` and make it as the event handler for the click of button. 
```cpp
74  void _m_remove_door(int exclude) 
75  { 
76 	std::vector<int> doors; 
77 	for(int i = 0; i < 3; ++i) 
78 	{ 
79 		if(i != exclude) 
80 			doors.push_back(i); 
        } 
81 	unsigned ts = (nana::system::timestamp() / 1000) % 2; 
82 	if(door_has_car_ == doors[ts]) 
83 		ts = (ts ? 0: 1); 
84 	door_[doors[ts]].enabled(false); 
85 	doors.erase(doors.begin() + ts); 
86 	std::string text  = "I know what's behind all the doors and"
87 		            "I remove a door which a goat behind it. \n"
88 		            "And now, do you want to stick with your decision"
89 		            " of Door No.X or do you want to change your choice"
90 		            " to Door No.Y?"; 
91 	char door_char = '1' + exclude; 
92 	std::string::size_type pos = text.find("Door No.X"); 
93 	text.replace(pos + 8, 1, 1, door_char); 
94 	door_char = '1' + doors[0]; 
95 	pos = text.find("Door No.Y"); 
96 	text.replace(pos + 8, 1, 1, door_char); 
97 	label_.caption(text); 
    } 
```   
Line 74 defines the `_m_remove_door()` to removes a door which is a goat behind it and 
is not picked by gamer. The parameter exclude is a door number that picked by gamer. 

Lines 76 to 80 create a `std::vector` object that contains the index of doors excluding 
the one of gamer picked. So the result of vector only contains two doors. 

Lines 81 to 85 choose a door in the vector randomly, if the door has a car behind it, 
change the choice to other one, the door which is chosen will be removed. A widget has two methods named `enabled()`, they are overloaded functions `void enabled(bool)` and 
`bool enabled() const`, used for setting or retrieving the state whether the widget can 
receive inputs from mouse and keyboard. If the enabled state of a button is set to false, 
the color of button text becomes gray and the button not works while clicking on it. 

Lines 86 to 97 prepare the text that asks gamer whether changes his choice after the first pick.
 
Now run the program. Verify that the shortcut keys Alt+1, Alt+2 and Alt+3 trigger the correct behavior. 
Press Tab key to navigate through the buttons with keyboard, the default tabstop order is the order in which the buttons were created. 

## Creating An Instance of the Form with `form_loader<form>()`  

In the previous chapters we provided examples of defining the form objects.  
They are usually local objects. When the local object goes out of scope, its destructor is called automatically. 
Sometimes we need to keep the object alive when it goes out of the scope: another way to create an object is to declare a pointer variable to the class of object and call the C++ new operator, which will allocate space for the object and call the constructor. In this case, the pointer variable must be explicitly deallocated with the delete operator. But the question is when shall we delete the pointer variable? 
We may better create the form object by using `form_loader` and Nana C++ Library will manage the `form` objects created by `form_loader` and destroy the objects when the user closes the form. For example:
```cpp
#include <nana/gui/wvl.hpp> 
int main() 
{ 
   using namespace nana; 
   form_loader<form>()().show(); 
   exec(); 
} 
```  
`nana::form_loader` is a template functor class. It creates an object of the template 
parameter class. `nana::form_loader` is useful when you create a `form` and don't want to 
take care about the lifetime of the object. Continuing with the next example, we see a `form` 
is created when the button is being clicked. 
```cpp
#include <nana/gui/wvl.hpp> 
#include <nana/gui/widgets/button.hpp> 
void click() 
{ 
	using namespace nana; 
	form_loader<form>()().show(); 
} 
int main() 
{ 
	using namespace nana; 
	form fm; 
	button btn(fm, nana::rectangle{10, 10, 150, 23}); 
	btn.caption("Open a new form"); 
	btn.events().click(click); 
	fm.show(); 
	exec(); 
} 
```
In fact, a `form_loader` object can be passed to `click` because it is a functor. 
Take a look at above code: `form` would not be shown immediately after initialization, 
and the `show()` method is need to call explicitly after creating the `form` by `form_loader`. 
Therefore, only an invisible `form` created by the `form_loader` object we can get, if we pass 
the `form_loader` object like above code to the `click`. A way to achieve it is by calling the 
`show()` method in that constructor of class, but in most instances, we are not enable to modify 
the code of the classes, and therefore we need a correct solution. The `form_loader` has two 
template parameters, the first is used to specify the type of the form and the second is a non-type 
template parameter with type `bool` named `IsMakeVisible`, used for determining whether making 
the `form` visible. So, we can specify the second template parameter by giving `true`, like this. 

	btn.events().click(form_loader<form, true>()); 

See also [this discussion](https://nanapro.codeplex.com/discussions/443128).  
### Modal Form  
Modal form is a modality of forms. It would handle all interactions with the user 
while the form is active. This is what makes the form modal: the user can not interact 
with the owner window until the form is closed. A Modal form is used to block the program 
execution and wait for the user input. For example:
```cpp
#include <nana/gui/wvl.hpp> 
#include <nana/gui/widgets/button.hpp> 
#include <iostream> 

void foo(const nana::arg_click& ei) 
{ 
	using namespace nana; 
	form fm(ei.window_handle, API::make_center(ei.window_handle, 400, 300)); 
	fm.caption("I am a modal form");
	std::cout<<"Block execution till modal form is closed"<<std::endl; 
	API::modal_window(fm); 
	std::cout<<"modal form is closed"<<std::endl; 
} 
int main() 
{ 
	using namespace nana; 
	form fm; 
	fm.caption("Click me to open a modal form"); 
	fm.events().click(foo); 
	fm.show(); 
	exec(); 
}
```  
Call `nana::API::modal_window()` to enable a modal form. Only if an owner is 
specified for the `form` initialization, will be the form enabled as modal form. The 
object `fm` in function `foo()` is created and specified `ei.window_handle` as its owner. The 
`ei.window_handle` refers to the form that is defined in function `main()`, and passed in the event argument. 


### Appearance of Window 
A window has an appearance. This appearance can be specified when a window is being created. 
To determine the appearance of a window there is a structure named `nana::appearance` with 
a `bool` member for each feature with can be included or excluded in the "apereance" of the windows `form`. 
But in practical development is hard to describe the style of the appearance using the struct `nana::appearance`.
If a form would to be defined without min/max button and sizable border, then

     nana::form form(nana::rectangle(x, y, width, height), nana::appearance(true, true, true, true, false, false, false));

This piece of code may be confusing because of the five parameter of the constructor of `nana::form`. So the library provides a helper class for making it easer.  For better readability and understandability Nana provides three templates classes to generate an appearance object:  
`nana::appear::decorate`, `nana::appear::bald` and `nana::appear::optional`. Each provide an operator 
that return a corresponding `nana::appearance` with predefined values. 
 ```cpp
     namespace nana {
	struct appear 
	{ 
		struct minimize; 
		struct maximize; 
		struct sizable; 
		struct taskbar; 
		struct floating; 
		struct no_activate; 
		template<   typename Minimize = null_type, 
					typename Maximize = null_type, 
					typename Sizable = null_type, 
					typename Floating = null_type, 
					typename NoActive = null_type   > struct decorate; 
		template<   typename Taskbar = null_type, 
					typename Floating = null_type, 
					typename NoActive = null_type, 
					typename Minimize = null_type, 
					typename Maximize = null_type, 
					typename Sizable = null_type   > struct bald; 
		template<   bool HasDecoration = true, 
					typename Taskbar = null_type, 
					typename Floating = null_type, 
					typename NoActive = null_type > struct optional; 
	}; }
```
These templates generate appearances. Every template receives the template parameters for specifying the attributes of the appearance. 

__`template nana::appear::decorate`__ is used to create an appearance of a window with "decoration". 
A window decoration in Windows is called the non-client area, such as title bar.

So, we can create a form without min/max button and sizable border like this:
  
       using nana::appear;
       nana::form form(nana::rectangle(x, y, width, height), decorate<taskbar>() );

![Decoration `appear::decorate<>()` - generating an appearance with a border and titlebar](https://github.com/qPCR4vir/nana-docs/blob/master/source/Decoration.jpg) 

The appearance created by `appear::decorate<>()` has a titlebar and borders that are draw by the platform- window manager. 
If a window needs a minimize button, it should be:
 
       appear::decorate<appear::minimize, appear::taskbar>()
 
__`nana::appear::bald`__ is used to create a window without decoration. 

![No decoration `appear::bald<>()`](https://github.com/qPCR4vir/nana-docs/blob/master/source/noDecoration.jpg) 

The appearance created by `nana::appear::bald<>()` has no titlebar and no 3D-look borders. 

The appearances of these figures were created by templates without specifying the template parameters. 
Each template provides some parameters, and each template parameter name indicates what attribute is supported
by the template. For example template `nana::appear::decorate` receives the parameters `nana::appear::minimize`, `appear::maximize`, `appear::sizable`, `appear::floating` and `appear::no_activate`. So, creating an appearance with decoration that has a minimize button and maximize button will be:  
```cpp
	#include <nana/gui/wvl.hpp> 
	int main() 
	{ 
		using namespace nana; 
		form fm(API::make_center(240, 160), 
		appear::decorate<appear::minimize, appear::maximize>()); 
		fm.show(); 
		exec(); 
	} 
```
![Decoration with minimize button and maximize button] (https://github.com/qPCR4vir/nana-docs/blob/master/source/minimize.jpg)

__`The nana::appear::optional`__ is used to create a window with decoration depending on the first non-type template parameter.

There is a feature for these templates: the order of template parameters does not affect 
the order of explicit specifying template parameters, the name of template parameters just 
tell you which attribute can affect the appearance. For example: 

     nana::appear::decorate<appear::minimize, appear::maximize>() 

creates an appearance that is the same as the result created by 

     nana::appear::decorate<appear::maximize, appear::minimize>()
 
`nana::appear::decorate<>()` creates an appearance that is the same as `nana::appear::decorate<int, int, int, int, int>()`,  because the type `int` is not wanted. 

The parameter of class template `nana::appear::decorate` can be `minimize`, `maximize`, `sizable`, `taskbar` and `floating`.

The parameter of class template `nana::appear::bald`     can be `taskbar` and `floating`.  

The parameter of class template `nana::appear::optional` can be `true`, `false`, `taskbar` and `floating`.

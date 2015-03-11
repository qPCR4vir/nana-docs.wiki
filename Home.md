Welcome to the nana-docs wiki!

# Nana C++ library.                

## What is Nana C++ Library? 

The Nana project is aimed at providing a software framework for cross-platform GUI programming, 
with commponents, such as graphics user interface and threads. Nana is a free/open-source 
library written in C++ with Object Oriented and Generic programing.

Nana is a C++ library, in Standard C++, that means it work great with modern C++ features, 
such as lambdas, concurrency and so on. It will give you wonderful experiences on GUI 
programming with C++11. Using its own widgets, drawing functions abstracted from the 
Nana abstract GUI system, it allows for writting programs on supported OS, such as Windows/Linux(X11).

Nana is a free/open-source library, it is distributed under *Boost Software License*, 
which is a lax, permissive non-copyleft free software license. Now, Nana is trying to 
build an active developer community to give help in using this library.

## [Installation](https://github.com/qPCR4vir/nana-docs/wiki/Installation) 
## [Introduction](https://github.com/qPCR4vir/nana-docs/wiki/Introduction)    
### Threading 
Nana is a thread-safe library and accessing a widget between threads is normalized. 
This is a great feature that makes programmer deliver the event answer to other thread easier.

	#include <nana/gui/wvl.hpp>
	#include <nana/threads/pool.hpp>
	void foo()
	{
	  //This function will be "called" in other thread created by thread pool.
	}
	int main()
	{
	  using namespace nana;
	  using namespace nana::threads;
 		pool thrpool;
 		form fm;
 		fm.events().click(pool_push(thrpool, foo));
 		fm.events().click(pool_push(thrpool, []{
 												  //A lambda is also allowed.
 										  }));
 		fm.show();
 		exec();
	}

### RAII  
This is an important feature. As shown in the above examples, as soon as a `form` object is created, 
its corresponding window is created, but the window is invisible till the `show()` is called 
for the `form` object. As soon as the `form` object is destructed, its corresponding window is 
closed: this conforms with the C++ object life-time concept.

### Cross-Platform Programming 
Nana C++ Library is designed to be used for cross-platform programming. 
Its first release was under Windows. Now, the library is ported to Linux(X11).

The Most Important Feature: Free

Nana C++ Library is an open-source; it's free for both commercial and non-commercial use.


## Hello World  

This lesson is indented to get you started programming with Nana.GUI. Let's read the simple HelloWorld code. 

	#include<nana/gui/wvl.hpp>
	#include <nana/gui/widgets/button.hpp>

	int main()
	 {
		 using namespace nana;

		 form fm;
		 fm.caption(STR("Hello World"));
		 button btn(fm, nana::rectangle(20, 20, 150, 30));
		 btn.caption(STR("Quit"));
		 btn.events().click(API::exit);
		 fm.show();
		 exec();
	 }

![Screenshot](Quit.jpg)

Walkthrough Line-by-line

	#include <nana/gui/wvl.hpp>

This line includes the Nana.GUI class definition. 

	#include <nana/gui/widgets/button.hpp>

This line includes the Nana.GUI.button class definition. 

	int main()
	{

The `main()` function is the entry point to the program. Almost always when using Nana.GUI, 
`main()` only needs to perform some kind of initialization before passing the control to the Nana.GUI 
library, which then tells the program about the user's actions via events.

    using namespace nana;

Specify the nominated namespace `nana` can be used in `main` function block scope. 
In this example, the names `form`, `button`, `events`, `API` and `exec` are defined in the namespace `nana`.
With this using-directive, we can use these names directly in the `main` function scope.

	form fm;

This is the first piece of window-system code. A `form` is created while the variable `fm` is defined.
The `form` is a window with title bar and a sizable border frame, it's fundamental that you can put 
some widgets above it. 

	fm.caption(STR("Hello World"));

Set the `form` to display the text "Hello World" in its title bar. 

	button btn(fm, nana::rectangle(20, 20, 150, 30));

After the `form`, a button is created. In its constructor arg-list, the first argument tells 
the `btn` who the parent window is, and the following arguments describe the position and size of `btn`. 

	btn.caption(STR("Quit"));

Set the `btn` to display the text "Quit". 

	btn.events().click(API::exit);

`event()` is a method that every Nana.GUI widgets provide, you can register an event callback 
by using it. We want to exit the program while a mouse clicks on the btn. Now, register a callback
function on `click` event. 

	form.show();

A form widget is never visible when you create it. You must call show() to make it visible. 

	::nana::exec();

This is where the main() passes the control to Nana.GUI, and exec() will return when the 
application exists. In exec(), Nana.GUI processes the message loop and passes every event 
on to the appropriate widgets. 

	}

You should now save and compile the program.

Further

	STR("Hello World")

What is `STR`? `STR` is a macro that tell your compiler a that the literal string is a  wide-byte string 
if `NANA_UNICODE` is defined in *config.hpp*, otherwise - multi-byte. With `STR` you can easier switch your program 
between multi-byte and wide-byte. 

\todo Better explain what STR() is. No run-time cost: just preprocesing, 100%. Clean and simple.

See [Use of std::string with char16_t or char32_t instead nana::string in c++11 version ](https://sourceforge.net/p/nanapro/discussion/general/thread/fc165711/)

See ...


	btn.events().click(nana::API::exit);

What is nana::API::exit? This is an API provided by Nana.GUI. Its prototype is
void exit(). If exit() is called, Nana.GUI destroy all the windows you've created and 
the exec() will return. Member event().click() has a template argument. The argument can be a
function or a functor with a  `const nana::arg_mouse&` parameter or not. 

Is it right to invoke exit() in an event callback? 

It is right because Nana.GUI guarantees a program correctnets even when an invalid GUI objects handle is accesses .




## Introduction   
[(Original site)](https://sourceforge.net/p/nanapro/blog/2012/11/preliminary-study-of-nana-c-library/)

Nana is a C++ framework with provides GUI, threads and file system API. 
It provides many basic classes and functions for cross-platform programming.
Although C++ is a powerful and syntax-agile language, in fact, many programmers don't 
like to do GUI in C++, because it seems to be very difficult. Some existing C++ GUI 
frameworks define their own rule that forced you write some stiff code that always causes 
some problems, such as leaving your code in a deep inheritance hierarchy, making maintenance 
painful. Now, the Nana C++ Library is an alternative, a pure C++ library that will guide you 
in doing GUI with your immense and extensive C++ knowledge/skill/idioms. It makes a great 
progress in doing GUI in C++.

How easy is to create a Hello World program with Nana?

	#include <nana/gui/wvl.hpp>
	#include <nana/gui/widgets/label.hpp>

	int main()
	{
  		using namespace nana;
  		form    fm;
  		label   lb(fm, fm.size());
 		lb.caption(STR("Hello, World"));
 		fm.show();
 		exec();
	}

Pretty easy, with understandable code. Nana brings very simple and reasonable concepts 
to keep it easy. Secondly, unlike other frameworks, that make you write stiff code due 
to name and syntax constraints, Nana can make your code more straightforward and readable. 
For example, answering an event.

	#include <nana/gui/wvl.hpp>
	#include <nana/gui/widgets/button.hpp>

	void clicked(const nana::arg_mouse&)
	{
		 //When the window  fm  is clicked, this function will be "called".
	}

	int main()
	{
 		using namespace nana;
 		form fm;
 		fm.events().click(clicked);
 		fm.show();
 		exec();
	}

The name of `clicked` function is not constrained. You can give it any other name you want. 
It is more straightforward than implementing an event handler from inheritance. 
In some situations, we don't need to care about the parameter of `clicked()` function, 
like in the example:

	void clicked() //NO parameter defined.
	{
 		//When the form is clicked, this function will be "called".
	}
	fm.events().click(clicked);    //Nana allows!

Very flexible, and keep your code simple. And this feature can be applied with function object.

What makes Nana so flexible?

Nana C++ Library does not contain any "extra compilers" to parse "special syntax", 
Nana uses 100% C++ and the template techniques make this library very powerful and 
flexible. Nana is unlike other template-based library that causes a lot of code bloat 
and requires programmers have template-skilled, it's newbie-friendly.

Nana is a complete C++ style library that compile on Visual C++ 2013/GCC 4.8 and later. 
If you are a C++ expert, Nana allows you to use lambda, a new feature of C++11, for event 
answering. Like this:

	fm.events().click( []{	//When the form is clicked, the object  	
			           			        //created by this lambda will be "called".
 						            });

or

	fm.events().click( [](const arg_mouse& ei){ 
										//When the form is clicked, the object created
 										//by this lambda will be "called", and I can
 										//read the parameter.
 								   });

Additionally, Nana would make code flexible with `std::bind` in C++11.
\subsection Threading Threading 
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


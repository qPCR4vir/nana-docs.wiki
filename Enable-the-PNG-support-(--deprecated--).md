
# :deprecated: see [Configuration of Third Party Libraries for Nana](https://github.com/cnjinhao/nana/wiki/Configuration-of-Third-Party-Libraries-for-Nana)
In the release of 0.2, Nana provides the support for PNG, but by defaul Nana disables the feature 
of PNG for easy and fast configuration.
The support for PNG is introduced to Nana C++ Library by employing [libpng](http://www.libpng.org), there are two strategies for the support:
1. use the libpng bundled with Nana;
2. use the libpng from operating system, it means that we have to install the libpng by ourselves.

### Enable the support for PNG

Open the config.hpp in nana include folder, you can find a line of comment like is

	//#define NANA_ENABLE_PNG

Cancel the comment to enable the support for PNG.
Now, the result looks like this:

	#define NANA_ENABLE_PNG 1
	#if defined(NANA_ENABLE_PNG)
	//Comment it for using the libpng from operating system.
	#define NANA_LIBPNG 1
	#endif

Keep the #defined NANA_LIBPNG for using the `libpng` bundled with Nana.
Comment it for using the libpng from operating system.
By default, Nana uses the libpng bundled with it in win32 package, and the libpng 
from operating system in linux X11 package.
After configuration, rebuild the Nana C++ Library, and create an application for trial.

	#include <nana/gui/wvl.hpp>
	#include <nana/gui/widgets/picture.hpp>
	#include <nana/gui/layout.hpp>
	int main()
	{
		using namespace nana;
		form fm;
		picture pic(fm);
		gird gd(fm);
		gd.push(pic, 0, 0);
		pic.load("a_png_file.png");
		fm.show();
		exec();
	}

Under Windows, link the static library of libpng in "%nana%/extrlib" folder.

libpng.a: For Dev-C++ and Code::Blocks

libpng.md.lib/libpng.md.x64.lib: For VC and Multi-threaded DLL runtime library.

libpng.mt.lib/libpng.mt.x64.lib: For VC and Multi-threaded runtime library.

Under Linux, modify the makefile and add a "-lpng" for compiler.


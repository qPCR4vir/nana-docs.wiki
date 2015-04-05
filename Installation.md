Basically, you copy the source code of nana (which is a tiny - 0.5 MB - .zip file) and tell your build system where it is. 
### Quick instructions:
+ [MS VC++ 2013 update 4 and the branch `hotfixes-1.0.1`:](https://github.com/qPCR4vir/nana-docs/wiki/Installation#instructions-for--ms-vc-2013-update-4)  
+ [Instructions at Jan for MinGW :books: ](https://github.com/qPCR4vir/nana-docs/wiki/Installation#quick-instructions-at-jan-books--for-mingw-distro---nuwennet)  

## Download
+ [Download from Sourceforge](https://sourceforge.net/projects/nanapro/)
+ [GitHub repository: download, clone or fork :octocat:](https://github.com/cnjinhao/nana)  

When you extract the library from its zip files, you have to install the library and configure it before using. 
There are the general steps to install the library:
## General

#### Some terms for this instruction:
+ *NanaPath*: The path where Nana's files are located.
+ *IDEName*: The name of a certain Integrated Development Environments. Such as vc2013.
+ *NanaStatic*: The generated Nana static linkage file. Ex: a `*.lib` or a `*.a` file.
+ *BoostPath*: The path where Boost C++ Libraries are located.

#### Step One:
Start the IDE you use, set C++ include path and library path.
+ Include Path: *NanaPath*/include
+ Library Path: *NanaPath*/extrlib ([for `png` support](https://github.com/qPCR4vir/nana-docs/wiki/Enable-the-PNG-support) ), *NanaPath*/build/bin/IDEName (to save the nana lib).

#### Step Two:
Create a static linkage library solution within a IDE which you use, and add all the files 
which are placed in *NanaPath*/source and in all its sub directories to the solution. 
Then compile the solution and you will get a static linkage file *NanaStatic* in the path *NanaPath*/build/bin/IDEName.

#### Step Three:
Write a program and use Nana to create a GUI, and compile it with the *NanaStatic* file linked. 
Make sure that enable the compiler for supports of RTTI, MultiThreading and exception.

### Instructions for  MS VC++ 2013 update 4   
(with the branch `hotfixes-1.0.1`:)  
+ Compile nana:  
  - Clone or [download](https://github.com/cnjinhao/nana/archive/hotfixes-1.0.1.zip) hotfixes-1.0.1 into the directory ` NanaPath `.  
  - Open the solution at ` NanaPath\build\vc2013\nana.sln `. It include only one project: *nana*.  
  - The library can be compiled in `Release` or `Debug` configurations for the platforms `Win32` or `x64`. An static library will be generated in the directory: ` NanaPath\build\bin\vc2013 ` with names in the form: ` nana_$(ConfigurationName)_$(PlatformShortName).lib `, for example: `nana_Debug_x86.lib`, `nana_Release_x64.lib`, etc. corresponding to your building options.     
+ Programming with Nana:    ( :bulb: just copy, rename and modify one of the paar of demo projects and filter files)  
  - Add to your application (executable) project using `PROJECT / Propierties / Configuration Propierties`:    
    + ` NanaPath\include ` to `VC++ Directory / Include Directories ` (here *NanaPath* is the absolute path to nana **or** the relative path from your project to nana) and   
    + ` NanaPath\build\bin\vc2013 ` to `VC++ Directory / Library Directories `.  
    + Finally add ` nana_$(ConfigurationName)_$(PlatformShortName).lib ` to ` Linker / Input / Additional Dependencies ` providing you use the same configuration name in your project that in the nana solution (or add the corresponding nana-lib name).    

#### Alternativelly:   
[This page can be outdated. Please visit the original :books:](http://nanapro.org/en-us/help/instl_lib_doc.htm).

1. Set directories   
    Set the Include Path *NanaPath*/include and the Library Path *NanaPath*/build/bin/IDEName and *NanaPath*/extrlib.   
    Open the directory of "%UserProfile%/AppData/Local/Microsoft/MSBuild/v4.0", the %UserProfile% is a system environment variable.    
    You will find some files with names like "Microsoft.CPP.XXX.user.props". Choose one of them for your target platform, and edit it as follow:  
    + Insert "NanaPath/include" to the section <IncludePath>.  
    + Insert "NanaPath/build/bin/IDEName(e.g. vc2013)" and "NanaPath/extrlib" to the section <LibraryPath>, and split them up with a semicolon.  

2. Compile Nana C++ Library
	
	Open "NanaPath/build/IDEName(e.g. vc2013)/Nana.sln" with Visual Studio. Click the menu Build->Rebuild All.  After building, a Nana Static (e.g. nana_debug.lib, nana_release.lib) file should be generated in "NanaPath/build/bin/IDEName".

3. Programming with Nana C++ Library
	
	Create a Win32 Application Project, and make it as an empty project.
	
	Change properties of the project. Open the solution Properties Dialog.

	MDd and MTd for Debug Mode; MD and MT for Release Mode.
	Choosing the MD/MDd or MT/MTd depends on the property which is chose for building the Nana.

	Link the NanaStatic file.

	Input the name of NanaStatic file, such as nana_debug.lib or nana_release.lib.

### Quick [instructions at Jan :books: ](http://nanapro.org/en-us/thread.php?id=1fd721fc943b44874ebbd562b1e7f982&stmp=1428241662227) for [MinGW Distro - nuwen.net](http://nuwen.net/mingw.html):  
(or make sure you have a distro with full thread support/or use boost thread support as a workaround, like in the suggested distro, but compile yourself)  

- use `cmake` (gui for simple setup) to compile `libnana.a`  
  + make sure you are disabling features you don't need (in my case `libpng`) to keep the library as small as possible to reduce link times.  
After this you can use the lib for creating your application:  
- make sure you are using the right precompiler definitions:  
  + `DSTD_THREAD_NOT_SUPPORTED`  
  + `DNANA_MINGW`  
  + `DNANA_UNICODE`  
- make sure u are using the right compiler definitions: `-std=c++11` or better  
- make sure you are linking against the right libraries:
  + `libnana.a`  
  + `libboost_system.a`  
  + `libgdi32.a`  
  + `libcomdlg32.a`  

If you need further help pls do not hesitate to let me know.  
best regards, jan  



### Code::Blocks
1. Set directories
	
	Click menu Settings->Compiler... to open Global compiler settings dialog. Then, select Search directories->Compiler tab.

	Add "NanaPath/include".
	
	Add "/usr/include/freetype2" when it is in Linux. (The path of freetype2 may be different, it depends on your system).
	
	And then, switch to the "Linker" and add "NanaPath/build/codeblocks".

2. Compile Nana C++ Library

	MinGW
	Configure the Boost C++ Library for Nana.C++11(Skip this step if you are installing Nana.C++03)

	The Boost C++ Library is required due to <thread>, <mutex> and <condition_variable> being not supported by MinGW 4.7.x
	1. Insert the Boost includ directory to the "Settings->Compiler...->Search directories->Compiler".
	2. Append the MinGW path(e.g "C:\Program Files\CodeBlocks\MinGW\bin") to the "Path" which is one of Global Environment Variables.
	3. Open the "BoostPath/boost/thread/detail/config.hpp" header file and find the following lines.
    
			# if defined(BOOST_THREAD_PATH_WIN32)
			#      if defined(BOOST_MSVC) || defined(BOOST_INTEL_WIN)

		and modify

			# if defined(BOOST_THREAD_PATH_WIN32)
			#      if defined(BOOST_MSVC) || defined(BOOST_INTEL_WIN) || defined(__MINGW32__) || defined(MINGW32) || defined(BOOST_MINGW32)
	4. Compile the Boost.Thread
    
			bjam toolset=gcc --build-type=complete --with-thread
	5. Add the Boost C++ Libraries to the Code::Blocks.
		
		"Settings->Compiler...->Linker Settings" add libraries in the following order.
			
			libboost_system-mgwXX-mt-s-XXX.a
			libboost_thread-mgwXX-mt-s-XXX.a
			libboost_chrono-mgwXX-mt-s-XXX.a
		
		(Wrong order may cause "undefined reference" linker errors)

	Start to compile.
    
	Open the "NanaPath/build/codeblocks/nana.cbp" and build it. Don't forget 
	
		"-std=c++0x" or "-std=c++11" 
	
	when building the Nana.C++11.

3. Programming with Nana C++ Library
	Create a project, then open "Project->Build options...->Compiler settings->Compiler flags", and enable "-std=c++11".
	Switch the tab to "Linker settings" in "Project build options", and link these static libraries in "Other linker options".
	##### Windows:
				- lnana -lgdi32 -lcomdlg32
	##### Linux:

				-nana -lX11 -lpthread -lrt -lXft
				-lpng (if the support of PNG is enabled)
				-lasound (if nana::audio::player is called)



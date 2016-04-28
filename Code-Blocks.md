( :no_entry:  ,  sorry, this is a very old version. It need to be updated. Please, if you have a successful experience, update this page)

1. Set directories
   - Click menu Settings->Compiler... to open Global compiler settings dialog. Then, select Search directories->Compiler tab.
   - Add "NanaPath/include".
   - Add "/usr/include/freetype2" when it is in Linux. (The path of freetype2 may be different, it depends on your system).
   - And then, switch to the "Linker" and add "NanaPath/build/codeblocks".

2. Compile Nana C++ Library
   - MinGW
       + The Boost C++ Library is required due to `<thread>`, `<mutex>` and `<condition_variable>` being not supported by MinGW **4.7.x**. Configure the Boost C++ Library: 
	     1. Insert the Boost include directory to the "Settings->Compiler...->Search directories->Compiler".
	     2. Append the MinGW path(e.g "C:\Program Files\CodeBlocks\MinGW\bin") to the "Path" which is one of Global Environment Variables.
	     3. Open the "BoostPath/boost/thread/detail/config.hpp" header file and find the following lines.

```
          # if defined(BOOST_THREAD_PATH_WIN32) 
          #      if defined(BOOST_MSVC) || defined(BOOST_INTEL_WIN)
```

  and modify

```
          # if defined(BOOST_THREAD_PATH_WIN32)
          #      if defined(BOOST_MSVC) || defined(BOOST_INTEL_WIN) || defined(__MINGW32__) || defined(MINGW32) || defined(BOOST_MINGW32)
```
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
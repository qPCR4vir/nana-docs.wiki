( Tested with v1.7.0 using codeblocks v17.12 on Windows )

### 1. Set directories
   - Click menu Settings->Compiler... to open Global compiler settings dialog. Then, select Search directories->Compiler tab.
   - Add "NanaPath/include".
   - And then, switch to the "Linker" and add "NanaPath/build/codeblocks".

### 2. Compile Nana C++ Library
    
* Open the "NanaPath/build/codeblocks/nana.cbp" 

* Open "Project->Build options...->Compiler settings->Compiler flags", and enable "-std=c++11"

* Open "Project->Build options...->Search Directories->Compiler", and add $(#nana) and $(#boost).  These are called global variables - the first time they are needed you will be prompted to enter the installation folders for nana and boost.

 * Build.  The library will be "NanaPath/build/codeblocks/libnana.a"

### 3. Programming with Nana C++ Library

 - Create a project, then open "Project->Build options...->Compiler settings->Compiler flags", and enable "-std=c++11".
 - Switch the tab to "Linker settings" in "Project build options", and add these libraries 
<pre>
	nana
        gdi32
        comdlg32
        stdc++fs
</pre>
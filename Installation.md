Basically, you copy the source code of nana (which is a tiny - 0.7 MB - .zip file) and tell your build system where it is. 
# General instructions:  [:books:](http://nanapro.org/en-us/documentation/instl_lib_doc.htm )
## Get Nana
+ [GitHub: fork :octocat:, clone or download and unzip](https://github.com/cnjinhao/nana) (but recommended: from the latest hotfix branch)  
+ [Sourceforge:  download ](https://sourceforge.net/projects/nanapro/) and unzip:

You have to compile the library (configure and build to generate the binary libs) before you can link it to your projects. This can be made with tools for build-automation or from an IDE. Cmake may help to create the files for those build systems.
These are the general steps to install the library:
## Installing

#### Some terms for this instruction:
+ *NanaPath*: The path where Nana's files are located.
+ *IDEName*: The name of a certain Integrated Development Environments. Such as vc2017.
+ *NanaStatic*: The generated Nana static linkage file. Example: a `*.lib` or a `*.a` file.

#### Step One:
Start the IDE you use, set C++ include path and library path.
+ Include Path: *NanaPath*/include
+ Library Path: [*NanaPath*/extrlib (Configuration of optional Third Party Libraries for Nana)](https://github.com/cnjinhao/nana/wiki/Configuration-of-Third-Party-Libraries-for-Nana) , *NanaPath*/build/bin/IDEName (to save the nana lib).

#### Step Two:
Create a static linkage library solution within a IDE/build system you use, and add all the files 
which are placed in *NanaPath*/source and in all its sub directories to the project. 
Then compile the solution and you will get a static linkage file *NanaStatic* in a path similar to *NanaPath*/build/bin/IDEName.

#### Step Three:
Write a program that use Nana to create a GUI, and compile it with the *NanaStatic* file linked. 
Make sure to enable the compiler supports for RTTI, MultiThreading and exception.


# Specific instructions: 

## by OS:

### - Windows
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VS2019, VS2017, XP
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [MinGW](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step)  
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code-Blocks)
+ [CLion](https://www.jetbrains.com/clion/) [QuickStart](https://www.jetbrains.com/clion/quickstart/)(with CMake and MinGW or Cygwin)

### - Linux
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [gcc](https://github.com/cnjinhao/nana/blob/master/build/makefile/makefile)
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code-Blocks-Linux)

### - MacOS
+ MacOS based on X11 through [XQuartz ](https://www.xquartz.org/) [ :octocat:](https://github.com/XQuartz/xorg-server) [pull #81](https://github.com/cnjinhao/nana/pull/81)
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)

## by build tools:
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt) - possible project file for CLion and MS Visual Studio.
+ [make :construction:](https://github.com/cnjinhao/nana/tree/master/build/makefile)
+ [bakefile :construction:](https://github.com/cnjinhao/nana/tree/master/build/bakefile)
        
    - See also: [CMake vs Make](http://prateekvjoshi.com/2014/02/01/cmake-vs-make/)

+ Support for CI build test: 
    * [Linux on Travis: (including all demos compilation) ![TravisCI build status](https://travis-ci.org/qPCR4vir/nana.svg)](https://travis-ci.org/qPCR4vir/nana) 
    * [Windows on AppVeyor![AppVeyor uild status](https://ci.appveyor.com/api/projects/status/5j79p9fi887usv7h?svg=true)](https://ci.appveyor.com/project/qPCR4vir/nana) 

        - What is [Conan?](https://conan.io/index.html) {Conan [is a Python program :octocat:  ](https://github.com/conan-io/conan)} [Nana-Conan](https://github.com/jacmoe/conan-nana)
        - What is [Travis?](https://docs.travis-ci.com/user/languages/cpp), First [time?](https://travis-ci.org/getting_started)
        - What is [AppVeyor?](http://www.appveyor.com/docs)
        - What is [Make?](https://www.gnu.org/software/make/){GNU Make [is a c program ](http://git.savannah.gnu.org/cgit/make.git/tree/), here the [Makefile Conventions](https://www.gnu.org/prep/standards/html_node/Makefile-Conventions.html#Makefile-Conventions)}
        - What is [CMake?](https://cmake.org/){CMake [is a C++ program :octocat:  ](https://github.com/Kitware/CMake), here the [VARIABLES](https://cmake.org/Wiki/CMake_Useful_Variables)}
        - What is [Bakefile?](http://docs.bakefile.org/en/latest/intro.html) {Bakefile [is a Python program :octocat:  ](https://github.com/vslavik/bakefile)}
        - What is :bulb:  [TeamCity](https://www.jetbrains.com/teamcity/)?
        - What is :bulb:  [Coverity Scan](https://scan.coverity.com/)? Find and fix defects in your open source project.  [Example (doxygen)](https://scan.coverity.com/projects/2860)
        - [More about continuous integration services.](https://github.com/integrations/feature/code)

## by compilers:
+ [gcc](https://github.com/cnjinhao/nana/blob/master/build/makefile/makefile), [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [MinGW-gcc](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step), [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VC2019, VC2017, [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ CLang: [Compiling Nana with Clang 8.0](https://github.com/cnjinhao/nana/wiki/Compiling-Nana-with-Clang-8.0), using [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)

## by IDE:
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VS2019, VS2017, XP, [CLang](http://blogs.msdn.com/b/vcblog/archive/2015/12/04/introducing-clang-with-microsoft-codegen-in-vs-2015-update-1.aspx), [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [CLion](https://www.jetbrains.com/clion/), [QuickStart](https://www.jetbrains.com/clion/quickstart/), (with CMake and GCC/G++ or Clang on OS X and Linux, MinGW, Cygwin or VC on Windows)
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code-Blocks)
+ [Eclipse](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step)
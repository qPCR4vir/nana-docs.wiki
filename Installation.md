Basically, you copy the source code of nana (which is a tiny - 0.6 MB - .zip file) and tell your build system where it is. 
# General instructions:  [:books:](http://nanapro.org/en-us/help/instl_lib_doc.htm )
## Get Nana
+ [Sourceforge:  download ](https://sourceforge.net/projects/nanapro/) and unzip:
+ [GitHub: download  and unzip, clone or fork :octocat:](https://github.com/cnjinhao/nana)  

You have to install the library (configure and build to generate the binary libs) before you can link it to your projects. This can be made with tool for build automation or from an IDE.
These are the general steps to install the library:
## Installing

#### Some terms for this instruction:
+ *NanaPath*: The path where Nana's files are located.
+ *IDEName*: The name of a certain Integrated Development Environments. Such as vc2015.
+ *NanaStatic*: The generated Nana static linkage file. Ex: a `*.lib` or a `*.a` file.
+ *BoostPath*: The path where Boost C++ Libraries are located.

#### Step One:
Start the IDE you use, set C++ include path and library path.
+ Include Path: *NanaPath*/include
+ Library Path: [*NanaPath*/extrlib (Configuration of Third Party Libraries for Nana)](https://github.com/cnjinhao/nana/wiki/Configuration-of-Third-Party-Libraries-for-Nana) , *NanaPath*/build/bin/IDEName (to save the nana lib).

#### Step Two:
Create a static linkage library solution within a IDE/build system you use, and add all the files 
which are placed in *NanaPath*/source and in all its sub directories to the project. 
Then compile the solution and you will get a static linkage file *NanaStatic* in the path *NanaPath*/build/bin/IDEName.

#### Step Three:
Write a program and use Nana to create a GUI, and compile it with the *NanaStatic* file linked. 
Make sure that enable the compiler for supports of RTTI, MultiThreading and exception.


# Specific instructions: 

## by OS:

### - Windows
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VS2015, VS2013, XP
+ [MinGW](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step)  
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code::Blocks)
+ [biicode (outdated)](https://www.biicode.com/qiangwu/nana)
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [bakefile](https://github.com/cnjinhao/nana/tree/master/build/bakefile)
+ [CLion](https://www.jetbrains.com/clion/) [QuickStart](https://www.jetbrains.com/clion/quickstart/)(with CMake and MinGW or Cygwin)

### - Linux
+ [gcc](https://github.com/cnjinhao/nana/blob/master/build/makefile/makefile)
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code::Blocks)
+ [biicode (outdated)](https://www.biicode.com/qiangwu/nana)
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)

### - MacOS
+ [MacOS based on X11 through XQuartz](http://nanapro.org/en-us/thread.php?id=6e10a7cb5c7e9242b55ec1d00d02f458&stmp=1446048703913) and [pull #81](https://github.com/cnjinhao/nana/pull/81)
+ [biicode (outdated)](https://www.biicode.com/qiangwu/nana)
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)

## by build tools:
+ [make :construction:](https://github.com/cnjinhao/nana/tree/master/build/makefile)
+ [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt) - possible project file for CLion.
+ [bakefile :construction:](https://github.com/cnjinhao/nana/tree/master/build/bakefile)
+ [biicode (outdated)![Build Status](https://webapi.biicode.com/v1/badges/qiangwu/qiangwu/nana/master)](https://www.biicode.com/qiangwu/nana) or [biicode (outdated)![Build Status](https://webapi.biicode.com/v1/badges/uwydoc/uwydoc/nana/master)](https://www.biicode.com/uwydoc/nana), biicode [CMakeLists.txt](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt), biicode [config] (https://github.com/cnjinhao/nana/blob/master/biicode.conf), biicode [nana-example](https://www.biicode.com/qiangwu/nana-example).
        
    - See also: [CMake vs Make](http://prateekvjoshi.com/2014/02/01/cmake-vs-make/)

+ Support for CI build test: 
    * [Linux on Travis: (including all demos compilation) ![TravisCI build status](https://travis-ci.org/qPCR4vir/nana.svg)](https://travis-ci.org/qPCR4vir/nana) 
    * [Windows on AppVeyor![AppVeyor uild status](https://ci.appveyor.com/api/projects/status/5j79p9fi887usv7h?svg=true)](https://ci.appveyor.com/project/qPCR4vir/nana) 
    * [biicode:![Build Status](https://webapi.biicode.com/v1/badges/qiangwu/qiangwu/nana-example/master)](https://www.biicode.com/qiangwu/nana-example) 

        - What is [biicode?](http://docs.biicode.com/c++.html) {biicode [is a Python program :octocat:  ](https://github.com/biicode/biicode)}
        - What is [Travis?](https://docs.travis-ci.com/user/languages/cpp), First [time?](https://travis-ci.org/getting_started)
        - What is [AppVeyor?](http://www.appveyor.com/docs)
        - What is [Make?](https://www.gnu.org/software/make/){GNU Make [is a c program ](http://git.savannah.gnu.org/cgit/make.git/tree/), here the [Makefile Conventions](https://www.gnu.org/prep/standards/html_node/Makefile-Conventions.html#Makefile-Conventions)}
        - What is [CMake?](https://cmake.org/){CMake [is a C++ program :octocat:  ](https://github.com/Kitware/CMake), here the [VARIABLES](https://cmake.org/Wiki/CMake_Useful_Variables)}
        - What is [Bakefile?](http://docs.bakefile.org/en/latest/intro.html) {Bakefile [is a Python program :octocat:  ](https://github.com/vslavik/bakefile)}
        - What is :bulb:  [TeamCity](https://www.jetbrains.com/teamcity/)?
        - What is :bulb:  [Coverity Scan](https://scan.coverity.com/)? Find and fix defects in your open source project.  [Example (doxygen)](https://scan.coverity.com/projects/2860)
        - [More about continuous integration services.](https://github.com/integrations/feature/code)

## by compilers:
+ CLang:  [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [MinGW](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step), [bakefile](https://github.com/cnjinhao/nana/tree/master/build/bakefile)
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VC2015, VC2013, [bakefile](https://github.com/cnjinhao/nana/tree/master/build/bakefile)
+ [gcc](https://github.com/cnjinhao/nana/blob/master/build/makefile/makefile)

## by IDE:
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VS2015, VS2013, XP, [CLang](http://blogs.msdn.com/b/vcblog/archive/2015/12/04/introducing-clang-with-microsoft-codegen-in-vs-2015-update-1.aspx) [CMake](https://github.com/cnjinhao/nana/blob/master/CMakeLists.txt)
+ [CLion](https://www.jetbrains.com/clion/), [QuickStart](https://www.jetbrains.com/clion/quickstart/), [FAQ](http://blog.jetbrains.com/clion/2014/09/clion-answers-frequently-asked-questions/), (with CMake and GCC/G++ or Clang on OS X and Linux, MinGW 3.*, [MinGW-w64 3.* - 4.*](https://dev.my-gate.net/2014/09/15/how-to-use-mingw-w64-with-clion/) or Cygwin 1.7.32 - 2.* on Windows)
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code::Blocks)
+ [Eclipse](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step)
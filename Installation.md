Basically, you copy the source code of nana (which is a tiny - 0.5 MB - .zip file) and tell your build system where it is. 
# General instructions: :construction: 
## Download
+ [Download from Sourceforge](https://sourceforge.net/projects/nanapro/)
+ [GitHub repository: download, clone or fork :octocat:](https://github.com/cnjinhao/nana)  

When you extract the library from its zip files, you have to install the library and configure it before using. 
These are the general steps to install the library:
## Installing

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
# Specific instructions: :construction: 
## by OS:
### - Windows
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VS2015, VS2013
+ [MinGW](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step)  
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code::Blocks)

### - Linux
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code::Blocks)

### - MacOS
+ [MacOS based on X11 through XQuartz](http://nanapro.org/en-us/thread.php?id=6e10a7cb5c7e9242b55ec1d00d02f458&stmp=1446048703913) and [pull #81](https://github.com/cnjinhao/nana/pull/81)

## by build tools:
+ [make :construction:](https://github.com/cnjinhao/nana/tree/master/build/makefile)
+ [cmake]()
+ [bakefile :construction:](https://github.com/cnjinhao/nana/tree/master/build/bakefile)
+ [biicode](https://www.biicode.com/qiangwu/nana)

## by compilers:
+ CLang
+ [MinGW](https://github.com/qPCR4vir/nana-docs/wiki/Install-and-use-nana-with-mingw---step-by-step)  
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VS2015, VS2013
+ [gcc](https://github.com/cnjinhao/nana/blob/master/build/makefile/makefile)

## by IDE:
+ [Code::Blocks](https://github.com/qPCR4vir/nana-docs/wiki/Code::Blocks)
+ [MS Visual Studio](https://github.com/qPCR4vir/nana-docs/wiki/MS-Visual-Studio): VS2015, VS2013
+ Eclipse
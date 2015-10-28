# Specific instructions: :construction: 
+ [The latest VS and the latest hotfix of nana: ](https://github.com/qPCR4vir/nana-docs/wiki/Thoughts-about-configurations-and-files-names-in-VS) (VS2015 and nana v1.1.3 :construction: )
+ [MS VC++ 2013 update 4 and the branch `hotfixes-1.0.1`:](https://github.com/qPCR4vir/nana-docs/wiki/Instructions-for--MS-VC---2013-update-4)  


### Alternativelly:   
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



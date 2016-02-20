# Building Nana for a Windows IDE <eclipse>:construction:
This is in no way going to be a precise step by step tutorial. Some general knowledge is presumed.<br>
<br>
I recommend using TDM-GCC instead of MinGW because TDM-GCC has the later versions of the tools needed to build **nana 1.3**.<br>
*Note MinGW most probably wont work anyway, unless it is updated in the future.*<br>
 1. Download and or use git to get the source code of nana and extract it to where you want (ie C:\libs\nana). This will be the **source code folder**<br>
 2. Install TDM-GCC as per the gui installer:
   - For 64 bit:
        - Create ==> MinGW-w64/TDM64 (32-bit and 64-bit) ==> TDM-GCC
    - For 32 bit
        - Create ==> MinGW/TDM (32-bit) ==> TDM-GCC.
 3. make sure gcc and g++ are installed by running 'g++ --version' in cmd
 4. open cmake gui<br>
    * *download it if you don't already have it installed*<br>
 5. input the **source code folder** (root of nana folder, the one we previous got from git or extracted. C:\libs\nana).
 6. input the **build folder** (where you want the library to be built), ie: "C:\libs\nana\build\bin\eclipse" or "C:\libs\nana\build\bin\netbeans" etc .
 7. click configure
 8. ** optionally you can change some options. Pun intended :laughing: 
 9. click Generate
 10. In cmd (I used git bash though): cd to the **build folder** and run mingw32-make (or make if the former doesn't work).

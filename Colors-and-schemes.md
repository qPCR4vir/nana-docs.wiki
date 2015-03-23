need creation! :construction:   
# `class nana::color` [:books:]().
The `class color` provides some useful interfaces, `from_rgb()`/`from_hsl()` to assign a `color`, and `blend()` to mix 2 colors. Here also defines some helper types to initialize a `color`.
```cpp
using namespace nana;
//nana::colors defines some named color.
//Refer to http://www.w3.org/TR/2011/REC-css3-color-20110607/
//4.3. Extended color keywords for more details.
color col0{colors::silver};

//nana::color_rgb that an number represents a color.
color col1{static_cast<color_rgb>(0x112233)}; //red=0x11,green=0x22,blue=0x33

//nana::color_argb/nana::color_rgba that an number represents a color with alpha channel.
color col2{static_cast<color_argb>(0xff112233)}; //alpha=0xff,red=0x11,green=0x22,blue=0x33
color col3{static_cast<color_rgba>(0x112233ff)}; //red=0x11,green=0x22,blue=0x33,alpha=0xff
```
These helper types are 32-bit length, and useful to initialize a `color` from a buffer of color data.
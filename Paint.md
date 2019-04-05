How do we paint in Nana? Paint is a namespace and this are related namespaces and classes:
 

# Namespaces 

#### [`detail`:construction: ](https://github.com/qPCR4vir/nana-docs/wiki/Paint#detail) [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/d3/d2a/namespacenana_1_1paint_1_1detail.html) | [`gadget`:construction: ](https://github.com/qPCR4vir/nana-docs/wiki/Paint#gadget) [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/d9/d0c/namespacenana_1_1paint_1_1gadget.html) | [`helper`:construction: ](https://github.com/qPCR4vir/nana-docs/wiki/Paint#helper) [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/dc/dd7/namespacenana_1_1paint_1_1helper.html)  | [`image_process`]()

# Classes
#### [graphics:construction:](https://github.com/qPCR4vir/nana-docs/wiki/graphics) [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/d6/d47/classnana_1_1paint_1_1graphics.html)| [fonts :construction: ]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/d4/d3c/classnana_1_1paint_1_1font.html) |[Image :construction: ]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/d9/de1/classnana_1_1paint_1_1image.html)
```cpp 
class   pixel_buffer 
class   image_accessor 
class   text_renderer 
```
See also:  [`drawing`](https://github.com/qPCR4vir/nana-docs/wiki/Drawing) [:books:](http://nanapro.org/en-us/documentation/utilities/drawing.htm), [Display & screen :construction: ]() [:books:](http://nanapro.org/en-us/documentation/utilities/screen.htm)
# Functions:
```cpp
pixel_color_t *  pixel_at (pixel_color_t *p, std::size_t bytes) 
```
  Seek a pixel address by using offset bytes. More...
 
```cpp  
const pixel_color_t *  pixel_at (const pixel_color_t *p, std::size_t bytes) 
nana::rectangle  valid_rectangle (const nana::size &s, const nana::rectangle &r) 
```  


## Some explanations:

### `gadget`
 
:construction:[ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/d9/d0c/namespacenana_1_1paint_1_1gadget.html) 

```cpp
void  close_16_pixels (::nana::paint::graphics &, int x, int y, unsigned style, const color &) 
```
```cpp
void  cross (::nana::paint::graphics &, int x, int y, unsigned size, unsigned thickness, const nana::color &) 
```

### `helper` 
:construction:[ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/dc/dd7/namespacenana_1_1paint_1_1helper.html) 

```cpp
struct   draw_string 
struct   draw_string_omitted 
struct   draw_string_auto_changing_lines 
struct   extent_auto_changing_lines 
template<typename F >  
void  for_each_line (const nana::char_t *str, std::size_t len, int top, F &f) 
```
### `detail`
:construction:[ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/d3/d2a/namespacenana_1_1paint_1_1detail.html) 


##### Namespace `algorithms`
:construction:[ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)](http://qpcr4vir.github.io/nana-docs/nana-doxy/html/de/dea/namespacenana_1_1paint_1_1detail_1_1algorithms.html) 
##### Classes 
```cpp
class   image_process_provider 
struct   drawable_deleter 
struct   bitmap_file_header 
struct   bitmap_info_header 
struct   rgb_quad 
struct   bitmap_info 
class   image_bmp 
class   image_ico 
class   image_png 
```
##### Functions 
```cpp
nana::size  drawable_size (drawable_type dw) 
std::unique_ptr< unsigned char[]>  alloc_fade_table (double fade_rate) 
nana::pixel_color_t  fade_color_intermedia (nana::pixel_color_t fgcolor, const unsigned char *fade_table) 
nana::pixel_color_t  fade_color_by_intermedia (nana::pixel_color_t bgcolor, nana::pixel_color_t fgcolor_intermedia, const unsigned char *const fade_table) 
void  blend (drawable_type dw, const nana::rectangle &area, pixel_color_t color, double fade_rate) 
nana::size  raw_text_extent_size (drawable_type dw, const nana::char_t *text, std::size_t len) 
nana::size  text_extent_size (drawable_type dw, const nana::char_t *text, std::size_t len) 
void  draw_string (drawable_type dw, const nana::point &pos, const nana::char_t *str, std::size_t len) 
void  free_fade_table (const unsigned char *) 
nana::pixel_color_t  fade_color (nana::pixel_color_t bgcolor, nana::pixel_color_t fgcolor, const unsigned char *const fade_table) 
int  toupper (int c) 
```
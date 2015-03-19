 :construction: [:books:](http://nanapro.org/en-us/help/utilities/drawing.htm)
The wrapper class `drawing` provides interfaces to draw graphics on the surface of a widget, having only a handle (`nana::window`) to it. You specifies a drawing method, and then everytime the widget redraws, the drawing method will be applied. 

Member types: `draw_fn_t` and `diehard_t`:`std::function<void(paint::graphics&)>` A function object type, wappers a function to draw.
A handle to a drawing method.

drawing(window handle);

determines whether the drawing object is invalid

Modifiers
draw

sets a drawing function.

void draw(const draw_fn_t& draw_fn);

void draw(draw_fn_t&& draw_fn);
draw_fn - 

a drawing function.

draw_diehard

sets a diehard drawing function.

diehard_t draw_diehard(const draw_fn_t& draw_fn);

diehard_t draw_diehard(draw_fn_t&& draw_fn);

A diehard drawing function is a drawing function, but it will not be removed by clear().
draw_fn - 

a drawing function.

erase

erases a diehard drawing function

void erase(diehard_t handle);

handle - 

the handle to a drawing function

clear

clears all non-diehard drawing functions

void clear();

 

Example

Draw a 10 X 10 red rectangle at point(5,5) 
#include <nana/gui.hpp>

int main()
{
     using namespace nana;
     form fm;
     drawing dw{fm}.draw([](paint::graphics& graph)
     {
         graph.rectangle(rectangle{5, 5, 10, 10},0xff0000, true);
     });
     dw.update();
     fm.show();
     exec();
}	
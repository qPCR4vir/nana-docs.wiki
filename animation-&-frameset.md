[Example: animate-bmp](https://github.com/qPCR4vir/nana-demo/blob/dev_nana_in_examples/Examples/animate-bmp.cpp)
# [nana::animation :octocat:  ]  (http://qpcr4vir.github.io/nana-docs/nana-doxy/dd/d57/classnana_1_1animation.html)
The class animation provides an easy way to display an animation or create an animated GUI.  

# [nana::frameset :octocat:  ]  (http://qpcr4vir.github.io/nana-docs/nana-doxy/dc/d2f/classnana_1_1frameset.html)
The class frameset holds the frames and frame builders. This class have reference semantics for efficiency.  
Images (the frames) can be set directly with `push_back (paint::image img)` and using a builder function with: `push_back (framebuilder fb, std::size_t length)`, where `lenght` is the number of frames to generate.  
That builder function have the type:  
`using 	framebuilder = std::function< bool(std::size_t pos, paint::graphics &gr, nana::size &sz)>`  


[Example: animate-bmp :octocat: ](https://github.com/qPCR4vir/nana-demo/blob/dev_nana_in_examples/Examples/animate-bmp.cpp)
```cpp
#include <nana/gui/wvl.hpp>
#include <nana/gui/animation.hpp>

int main()
{
    using namespace nana;
   
    //Build frames
    frameset fset;
    fset.push_back(nana::paint::image(STR("../Examples/a_pic0.bmp")));
    fset.push_back(nana::paint::image(STR("../Examples/a_pic1.bmp")));
    fset.push_back(nana::paint::image(STR("../Examples/a_pic2.bmp")));

    //A widget to display animation.
    form fm;
    fm.show();

    animation ani;
    ani.push_back(fset);
    ani.output(fm, nana::point(5,5));
    ani.looped(true);
    ani.play();

    exec();
}
```
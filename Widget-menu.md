 # menu

[Doxygen description of pop-up menu](http://qpcr4vir.github.io/nana-doxy/html/d2/d1a/classnana_1_1menu.html)  Note that the example code in the doxygen docs for menu is hopelessly out of date - ignore.

### Usage ( v1.7 )

```C++
#include <nana/gui.hpp>
#include <nana/gui/widgets/menu.hpp>
int main()
{
    using namespace nana;

    form fm;

    // build menu
    menu mobj;
    mobj.append("Item 0");
    mobj.append("Item 1", [](menu::item_proxy&)
    {
        msgbox m("Item 1 selected");
        m.show();
    });

    // pop-up menu when right mouse button pressed
    fm.events().mouse_down([&](const arg_mouse& arg)
    {
        if( arg.right_button )
            mobj.popup_await ( fm, arg.pos.x, arg.pos.y);
    });
    fm.show();
    exec();
}
```
<hr>

# menubar

[Doxygen description of menubar](http://qpcr4vir.github.io/nana-doxy/html/d3/dc0/classnana_1_1menubar.html)

Use to display a menu toolbar across top of application window.

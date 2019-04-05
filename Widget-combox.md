# Combox

![](https://github.com/qPCR4vir/nana-docs/raw/master/source/combox.png)

[Doxygen description of combox](http://qpcr4vir.github.io/nana-doxy/html/de/d10/classnana_1_1combox.html)

### Usage

```C++
#include <nana/gui.hpp>
#include <nana/gui/widgets/combox.hpp>
#include <nana/gui/widgets/label.hpp>
int main()
{
    nana::form fm;

    // construct combox to display on form
    nana::combox cb( fm );
    
    // location on form
    cb.move( {20, 20, 100, 25 });
    
    // specify available options
    cb.push_back("item 1");
    cb.push_back("item 2");
    cb.push_back("item 3");
    cb.push_back("item 4");

    // construct status label
    nana::label status( fm );
    status.move( {20,60, 200, 25} );

    cb.events().text_changed([&]
    {
        // display user's choice
        status.caption( cb.caption() + " selected");
    });

    fm.show();

    nana::exec();
}
```
# checkbox

[Doxygen description of checkbox](http://qpcr4vir.github.io/nana-doxy/html/db/dff/classnana_1_1checkbox.html)

### Usage:

```C++
#include <nana/gui/widgets/checkbox.hpp>

/// Construct checkbox to be displayed in panel
nana::checkbox cb( panel );

/// move to location in panel
cb.move( { topleftX, topleftY, width, height } );

/// label the checkbox
cb.caption( "Toggle truth" );

/// respond when it is toggled
cb->events().click([this]
{
     if( ! cb.checked() )
          status.caption("false");
     else
          status.caption("true");
});
```

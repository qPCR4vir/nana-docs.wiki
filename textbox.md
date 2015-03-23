:construction: [:books:](http://nanapro.org/en-us/help/widgets/textbox.htm)


## Highlight in Textbox

Interface for textbox to define a group of highlighted words:    
`set_highlight()` defines a scheme.
`set_keywords()` appends the strings to the specified scheme, and these two bool parameters represent "case sensitive" and "whole word match".  
It's easy-to-use.

```cpp
using namespace nana;

//textbox tb;
tb.set_highlight ( "sqlrev" , colors::dark_blue, colors::yellow);
tb.set_keywords  ( "sqlrev" , false, true, { "select", "from", "where"});

tb.set_highlight ( "table-name", colors::red, {});
tb.set_keywords  ( "table-name", false, true, { "studentbase" });

tb.set_highlight ( "field", colors::deep_sky_blue, {});
tb.set_keywords  ( "field", false, true, { "score" });
```



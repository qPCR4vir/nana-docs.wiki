:construction: [:books:](http://nanapro.org/en-us/help/widgets/textbox.htm)


## Highlight in Textbox

Interface for textbox to define a group of highlighted words:   
Define a scheme:     
```cpp
void set_highlight(const std::string& name, const color& fgcolor, const color& bgcolor); 
```
```cpp
void set_keywords(const std::string& name, bool case_sensitive, bool whole_word_match, std::initializer_list<nana::string> kw_list);   
void set_keywords(const std::string& name, bool case_sensitive, bool whole_word_match, std::initializer_list<std::string> kw_list_utf8);   
```

 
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

Another example:
```cpp
_textBox.set_highlight("place_keywords", nana::colors::blue, nana::colors::white);
_textBox.set_keywords ("place_keywords", true,true, { "arrange", "collapse", "gap", "grid", 
                                "margin", "min", "max", "repeated", "variable", "vertical", "vert", "weight", "horizontal" });
_textBox.set_highlight("place_simbols", nana::colors::blue, nana::colors::yellow);
_textBox.set_keywords ("place_simbols", true,false, {"<",">", "|", "%", "[","]" });
```
 ![](https://raw.githubusercontent.com/qPCR4vir/nana-docs/master/source/textbox.png)
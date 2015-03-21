[:books:](http://nanapro.org/en-us/help/utilities/place.htm)  [:octocat:](http://qpcr4vir.github.io/nana-docs/nana-doxy/d1/d87/classnana_1_1panel.html)  
The class place is used for layout management. Generally, an object of class place bind to a widget, and it automatically positions and resizes widgets which are the children of the binded widget.
The desired format or layout is set with `div(const char* div_text);` which cause a default, root field (surface of binded widget), to be divided into others fields in the specified form. Then the children widgets are inserted into a specified field for layouting, using a map-like notation. The field is a basic concept for place. There are four different types of fields. Each type describes how widgets are positioned. These types of fields are: 
 
Types      | Description
-----------|----------------------------------------------------------------------
Horizontal | Widgets are positioned horizontally, such as the buttons in a Windows task bar. This is the default. 
Vertical   | Widgets are positioned vertically, such as the items in a menu.
Grid       | Widgets are positioned like a grid, such as keys on the keyboard.
Splitter   | A splitter bar is used for adjusting the size of fields on both sides of it. 


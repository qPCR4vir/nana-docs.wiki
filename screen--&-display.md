# [nana::screen:octocat:](http://qpcr4vir.github.io/nana-docs/nana-doxy/d4/d02/classnana_1_1screen.html)
<nana/gui/screen.hpp>
The class `screen` provides some functions to get metrics of monitors. 

`desktop_size()` gets the size in pixels of whole virtual desktop (static function)    
`primary_monitor_size()` gets the resolution in pixels of the primary monitor (static function). If there is only one monitor installed in the system, the return value is equal to `desktop_size`'s.    

`reload()` Reload has no preconditions, it's safe to call on moved-from  
`from_point()` gets a reference to the display monitor that contains the specified point  
`from_window()` gets a reference to the display monitor that contains the specified window  
`count()` gets the number of display monitors installed in the system  
`get_display(index)` gets a reference to the display monitor with the specified index. If the specified index does not exist, it `throw std::logic_error("no primary monitor found")`   
`get_primary()` gets a reference to the primary display monitor  
`for_each(std::function< void(display &)>)` applies a give function to all display monitors

# [nana::display:octocat:](http://qpcr4vir.github.io/nana-docs/nana-doxy/d5/d8f/classnana_1_1display.html)   
<nana/gui/screen.hpp>

The class `display` is an interface to manipulate a display monitor. It can't be instantiated manually, please use class `screen` to get a display monitor.  
The member function `get_index()` return the index of the display monitor.   
The member function `area()` returns the positional coordinates and size of the display device in reference to the desktop virtual area while `workarea()` return ...   
The other function is: `is_primary_monitor()` 


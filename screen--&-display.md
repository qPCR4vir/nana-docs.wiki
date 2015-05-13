# nana::screen  
<nana/gui/screen.hpp>
The class `screen` provides some functions to get metrics of monitors. 

`desktop_size()` gets the size of whole virtual desktop  
`primary_monitor_size()` gets the resolution of primary monitor  
`from_point()` gets a display monitor that contains a specified point  
`from_window()` gets a display monitor that contains a specified window  
`count()` gets the number of display monitors installed in the system  
`get_display()` gets the display monitor with a specified index  
`get_primagets()` the primary display monitor  
`for_each()` applies a give function to all display monitors

# nana::display  
<nana/gui/screen.hpp>

The class `display` is an interface to manipulate a display monitor. It can't be instantiated manually, please use class `screen` to get a display monitor.  
The member function `get_index()` return the index of the display monitor.   
The member function `area()` returns the positional coordinates and size of the display device in reference to the desktop virtual area while `workarea()` return ...   
The other function is: `is_primary_monitor()` 


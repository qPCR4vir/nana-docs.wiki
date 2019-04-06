# Widgets  

An introduction to the widgets, with code examples showing basic usage of the widgets. ( [A note about the code examples.](https://github.com/qPCR4vir/nana-docs/wiki/Introductory-Usage-Example-Code) )

* [form](https://github.com/qPCR4vir/nana-docs/wiki/Widget-form) The application window.
* [base widget](http://nanapro.org/en-us/documentation/page.php?u=/widgets/widget) Stuff every widget can do.
* [panel](https://github.com/qPCR4vir/nana-docs/wiki/Widget-panel)  Displays other widgets.
* [button](https://github.com/qPCR4vir/nana-docs/wiki/Widget-button)  Responds to user clicks.
* [label](https://github.com/qPCR4vir/nana-docs/wiki/Widget-label) Displays some text.
* [textbox](https://github.com/qPCR4vir/nana-docs/wiki/textbox) User enters some text.
* [checkbox](https://github.com/qPCR4vir/nana-docs/wiki/Widget-checkbox) User toggles a boolean.
* [group](https://github.com/qPCR4vir/nana-docs/wiki/Widget-group) Display frame and title around other widgets.
* [radiobutton](https://github.com/qPCR4vir/nana-docs/wiki/Widget-radiobutton) User selects from displayed options.
* [combox](https://github.com/qPCR4vir/nana-docs/wiki/Widget-combox) User selects from drop-down list.
* [menu](https://github.com/qPCR4vir/nana-docs/wiki/Widget-menu) User selects from pop-up list.
* [slider](https://github.com/qPCR4vir/nana-docs/wiki/Widget-slider) User selects value from graphical number range.
* [spinbox](https://github.com/qPCR4vir/nana-docs/wiki/Spinbox) User selects value from text range.
* [filebox](https://github.com/qPCR4vir/nana-docs/wiki/Widget-filebox) User selects file.
* [messagebox](https://github.com/qPCR4vir/nana-docs/wiki/Message-box) Display pop-up window with message.
* [inputbox](https://github.com/qPCR4vir/nana-docs/wiki/inputbox) User selects multiple values
* [scroll](https://github.com/qPCR4vir/nana-docs/wiki/Widget-scroll) Displays large panel in small window.

### todo
 * categorize
 * datechooser
 * listbox
 * progress
 * toolbar
 * tabbar
 * treebox

# Widgets in detail

An older list of widgets.  The pictures are good for selecting the widget you need, if you are unfamiliar with their names.  Some widgets in this list have not yet been added to the introductory list. The odd little icons sprinkled about are intended to link to alternative documentation sources - I find it best to ignore them. Many of the links are broken, lead to documentation that is far too detailed for anyone but an expert, or is seriously outdated.

Name | ..........................Picture............................
-----|----------------------
[button ](https://github.com/qPCR4vir/nana-docs/wiki/Widget-button)[ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d7/dc0/classnana_1_1button.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/button.htm) Responds to user clicks.| ![](https://github.com/qPCR4vir/nana-docs/blob/master/source/Quit.jpg)
[categorize :books: ](http://www.nanapro.org/en-us/documentation/widgets/categorize.htm)[ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d5/d30/classnana_1_1categorize.html) Represent an architecture of categories and what category is chosen. The categorize widget can be used for representing a path of a directory or the order of a hierarchy. | ![](http://www.nanapro.org/en-us/documentation/widgets/images/categorize.png)
[checkbox]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/db/dff/classnana_1_1checkbox.html),  [ :books:  ](http://www.nanapro.org/en-us/documentation/widgets/checkbox.htm)  With the radio mode, users make a choice among a set of mutually exclusive, related options. Users can choose one and only one option.  | inside a group ![](http://www.nanapro.org/en-us/documentation/widgets/images/group_checkbox.png)  
[combox](https://github.com/qPCR4vir/nana-docs/wiki/Widget-combox)[ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) at: ](http://qpcr4vir.github.io/nana-doxy/html/de/d10/classnana_1_1combox.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/combox.htm) This widget is a combo box which consists of a list box combined with a textbox. The list box should drop down when the user selects the drop-down arrow next to the control. The text can be editable.  | ![](https://github.com/qPCR4vir/nana-docs/blob/master/source/combox.png)
[date_chooser]() ,  [ :books:  ](http://www.nanapro.org/en-us/documentation/widgets/date_chooser.htm) A graphical user interface for choosing a date. | ![]()  
[form]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d6/d57/classnana_1_1form.html),  [ :books:  ](http://www.nanapro.org/en-us/documentation/widgets/form.htm) Represents a popup window. Overall it is a root widget(see [Overview of widgets](http://www.nanapro.org/en-us/documentation/widgets/overview.htm)) which attaches the OS/Windowing system native window. | ![]()  
[group]() ,  [ :books:  ](http://www.nanapro.org/en-us/documentation/widgets/group.htm) A group box provides a frame, a title, and displays various other widgets inside itself. It automatically lays out the child widgets if these child widgets are inserted into the group internal place field.  |  ![](https://cloud.githubusercontent.com/assets/1911982/7114289/44705d30-e1dc-11e4-87b6-baab71f7436d.png)  see also spinbox and checkbox images
[label ](https://github.com/qPCR4vir/nana-docs/wiki/Widget-listbox), [:books:](http://nanapro.org/en-us/documentation/widgets/label.htm) It can be a very simple static text, or a sofisticated formated, aligned and responsible to commands (enter, leave and click) dynamic text label including imagenes. You can get the precalculated exact size. Examples: [1](https://github.com/qPCR4vir/nana-demo/blob/master/Examples/label_listener.cpp)    |   ![Label with image](https://github.com/qPCR4vir/nana-docs/blob/master/source/label_image_60p.png)
[listbox](https://github.com/qPCR4vir/nana-docs/wiki/Widget-listbox) [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d1/dda/classnana_1_1listbox.html), [:books:](http://nanapro.org/en-us/documentation/widgets/listbox.htm) list of categories with in turn contain items. A category is a text that can be expanded to show the items. Cotegories and items can be selected and checked. An item is formed by columns (fields) corresponding to the headers. Drag the header to reisize or reorganize it. Click on a header reorder the list up and down alternatively | ![](https://github.com/qPCR4vir/nana-docs/blob/master/source/listbox_sec_60p.jpg)
[menu]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d2/d1a/classnana_1_1menu.html),  [ :books:  ](http://www.nanapro.org/en-us/documentation/widgets/menu.htm) A list of items that specify options or group of options for an application. | ![](http://qpcr4vir.github.io/nana-doxy/html/gap_of_menu.png)  
[menubar]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d3/dc0/classnana_1_1menubar.html),  [ :books:  ](http://www.nanapro.org/en-us/documentation/widgets/menubar.htm) Is a toolbar at the top of window for popuping menus. | ![]()  
[nested_form]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/dd/d8b/classnana_1_1nested__form.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/nested_form.htm) Represents a native window to be a child of other form. Overall it is a root widget(see Overview of widgets) which attaches the OS/Windowing system native window. It represents a form as a child of other form, using this feature, you can dock other native windows to the nested form, such as a web browser ActiveX control. | ![]()  
[panel]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d1/d87/classnana_1_1panel.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/panel.htm) For placing other widgets | ![]()  
[picture]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d2/d9f/classnana_1_1picture.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/picture.htm) Rectangle area for displaying an image.  | ![]()  
[progress]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d2/d93/classnana_1_1progress.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/progress.htm) A progress bar with two possible styles: known amount, and unknown amount value (goal). In unknown style the amount is ignored and the bar is scrolled when value change. | ![]()  
[scroll]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d6/da3/classnana_1_1scroll.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/scroll.htm) Provides a way to display an object which is larger than the window's client area. | ![]()  
[slider]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d8/d54/classnana_1_1slider.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/slider.htm) A slider widget wich the user can drag for tracking. | ![]()  
[spinbox](https://github.com/qPCR4vir/nana-docs/wiki/Spinbox). Choose a value in the specified range. Supports groups of integers, doubles or texts.| ![](http://www.nanapro.org/en-us/documentation/widgets/images/group_widgets.png)
[toolbar](https://github.com/qPCR4vir/nana-docs/wiki/Widget-toolbar) [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/dc/d3d/classnana_1_1toolbar.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/toolbar.htm) a control bar that contains buttons  | ![]() 
[tabbar]() [ ![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10) ](http://qpcr4vir.github.io/nana-doxy/html/d6/d10/classnana_1_1tabbar.html),  [ :books:  ](http://nanapro.org/en-us/documentation/widgets/tabbar.htm) Analogous to dividers in a notebook or the labels in a file cabinet. | ![](https://github.com/qPCR4vir/nana-docs/blob/master/source/tabbar.png)  
[textbox](https://github.com/qPCR4vir/nana-docs/wiki/textbox) Provides a widget that is used to input and display text. It supports three modes: single line, multiple lines and line wrap.| ![](https://raw.githubusercontent.com/qPCR4vir/nana-docs/master/source/textbox.png)
[treebox:books:](http://nanapro.org/en-us/documentation/widgets/treebox.htm) Displays a hierarchical list of items, such as the files and directories on a disk. The nodes contain a text and can be (events) expanded, checked, selected and hovered. Data of `any` type can be optionally atached to each node using [item_proxy:books:](http://nanapro.org/en-us/documentation/widgets/treebox-item_proxy.htm)   |   ![](https://raw.githubusercontent.com/qPCR4vir/nana-docs/master/source/treebox_60p.png)
[]() [ :octocat: ](),  [ :books:  ]()  | ![]()  


![demo win](https://github.com/qPCR4vir/nana-docs/blob/master/source/widget_demo_win.jpg)
![demo linux](https://github.com/qPCR4vir/nana-docs/blob/master/source/widget_demo_linux.jpg)
 



 


 

 
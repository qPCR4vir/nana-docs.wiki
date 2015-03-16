There are two interfaces to set an icon for a window which is a `root_widget`, such as `form` 
and `nested_form`. They are defined in namespace `nana::API`.

```cpp
	void window_icon_default(const nana::paint::image&);
	void window_icon(nana::window, const nana::paint::image&);
```

`window_icon_default()` sets a default icon, and after calling it, all windows will set 
the default icon automatically while they are creating.
Although the Nana C++ Library is aimed for cross-platform, there is a distinction in Nana 
between Windows and Linux(X11). The icon of a window only could be an ICON file in Windows. 
If cross-platform is desired, the code should be treated differently.

```cpp
	using namespace nana;
	form fm;
	#if defined(NANA_WINDOWS)
	API::window_icon(fm, nana::paint::image(STR("icon.ico")));
	#else
	API::window_icon(fm, nana::paint::image(STR("icon.bmp")));
	#endif
```

Under Windows, the icon of window is the icon of .exe file usually. The icon file is 
stored in the .exe file as a resouce. To set the icon resource for the window, we just 
open the exe with class image in this way.

	API::window_icon_default(nana::paint::image(STR("program.exe")));

or

	API::window_icon(a_form_object, nana::paint::image(STR("program.exe")));

Posted in Nana C++ Library | Tags: c++, Cross-platform, gui, nana

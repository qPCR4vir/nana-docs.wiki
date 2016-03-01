The `class nana::msgbox` is used for displaying a modal dialog box to prompt a brief message. A brief example.

	nana::msgbox m("msgbox example");
	m << "This is a msgbox example.";
	m();

![Modal dialog box to prompt a brief message](https://github.com/qPCR4vir/nana-docs/blob/master/source/msgbox.jpg)

The msgbox has a C++ stream-like style, so we can easily display strings, numbers and all objects 
whose type overloads an `operator<<()` for `std::ostream`.
Sometimes, the application should ask user for a decision, for example, ask user whether to exit.

	void when_exit(const nana::arg_unload& ei)
	{
		nana::msgbox m(ei.window, "msgbox example", nana::msgbox::yes_no);
		m.icon(m.icon_question;
		m << "Are you sure you want to exit the game?");
		ei.unload.cancel = (m() != m.pick_yes);
	}
	int main()
	{
		nana::form fm;
		fm.events().unload(when_exit);
		fm.show();
		nana::exec();
	}

![Exit game](https://github.com/qPCR4vir/nana-docs/blob/master/source/exitgame.jpg)

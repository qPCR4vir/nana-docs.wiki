The `class nana::msgbox` is used for displaying a modal dialog box to prompt a brief message. A brief example.

	nana::msgbox m(STR("msgbox example"));
	m<<STR("This is a msgbox example.");
	m();

![Figure 1.1 Hello Nana](https://github.com/qPCR4vir/nana-docs/blob/master/source/HelloNana.jpg)
![Modal dialog box to prompt a brief message](https://github.com/qPCR4vir/nana-docs/blob/master/source/msgbox.jpg)

The msgbox is a C++ stream style, so we can easy display strings, numbers and all the objects 
whose type overloads an `operator<<()` for `std::ostream`.
Sometimes, the application should ask user for a decision, for example, ask user whether to exit.

	void when_exit(const nana::arg_unload& ei)
	{
		nana::msgbox m(ei.window, STR("msgbox example"), nana::msgbox::yes_no);
		m.icon(m.icon_question);
		m<<STR("Are you sure you want to exit the game?");
		ei.unload.cancel = (m() != m.pick_yes);
	}
	int main()
	{
		using namespace nana;
		form fm;
		fm.events().unload(when_exit);
		fm.show();
		exec();
	}

![Exit game](https://github.com/qPCR4vir/nana-docs/blob/master/source/exitgame.jpg)

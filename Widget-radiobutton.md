# radio button

![](https://camo.githubusercontent.com/46c6db7d7b92c041c25a4cb431e252da0ad205c7/687474703a2f2f7777772e6e616e6170726f2e6f72672f656e2d75732f646f63756d656e746174696f6e2f776964676574732f696d616765732f67726f75705f636865636b626f782e706e67)

[Doxygen description of radio_group](http://qpcr4vir.github.io/nana-doxy/html/d4/de4/classnana_1_1radio__group.html)

There is no radio button widget.  Instead, add checkboxes to a radio_group and they will be transformed into a group of radio buttons.

```C++
    // construct checkboxes to be displayed on fm
    nana::checkbox rb1( fm );
    nana::checkbox rb2( fm );
    nana::checkbox rb3( fm );

    // Convert checkboxes to radiobuttons by adding to radio_goup
    nana::radio_group rg;
    rg.add( rb1 );
    rg.add( rb2 );
    rg.add( rb3 );

    // locate on fm
    rb1.move({ 20,20, 100,25});
    rb2.move({ 20,50, 100,25});
    rb3.move({ 20,80, 100,25});

    // captions
    rb1.caption("Option 1");
    rb2.caption("Option 2");
    rb3.caption("Option 3");
```
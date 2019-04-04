# Button

![](https://github.com/qPCR4vir/nana-docs/blob/master/source/Quit.jpg)

[![](https://avatars2.githubusercontent.com/u/1300762?s=25&v=10)Doxygen description of button](http://qpcr4vir.github.io/nana-doxy/html/d7/dc0/classnana_1_1button.html)

### Usage:

```C++
// Construct button to be displayed on panel
nana::button btn( panel );

// Locate button in panel
btn.move( { topleftX, topleftY, width, height } );

// show text on button
btn.caption( "Press here" );

// click event handler
btn.events().click([&status]
{
     status.caption("You pressed");
});
```
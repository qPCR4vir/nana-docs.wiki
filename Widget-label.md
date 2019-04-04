# Label

[Doxygen description of label](http://qpcr4vir.github.io/nana-doxy/html/dd/d8c/classnana_1_1label.html)

### Usage:

```C++
// Construct label to be displayed on panel
nana::label lbl( panel );

// Locate in panel
lbl.move( { topleftX, topleftY, width, height } );

// show text
lbl.caption( "A GUI!" );
```
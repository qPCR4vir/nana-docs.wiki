# filebox

[Doxygen description](http://qpcr4vir.github.io/nana-doxy/html/d0/d73/classnana_1_1filebox.html)

### Usage ( v1.7 )

```C++
    nana::filebox fb(fm,true);
    fb.title("Mixer Logs");
    fb.init_path("C:\\ProgramData\\pinmed\\pelexmixer");
    fb.add_filter("Log File", "*.log");
    fb.add_filter("All Files", "*.*");

    auto path = fb.show();
    if( ! path.empty() )    //When user clicked 'OK'
    {
        text.load( path[0].string() );
    }
```

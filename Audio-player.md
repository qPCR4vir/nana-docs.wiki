# [nana::audio::player :octocat: ](http://qpcr4vir.github.io/nana-docs/nana-doxy/d3/da1/classnana_1_1audio_1_1player.html)  
A class for playing an audio file.  
`player(const nana::string& audio_file)` or `bool open(const nana::string& audio_file)` set the file, wich can then be `play()` or `close()`.  
  
Examples: [multithread:octocat:](http://qpcr4vir.github.io/nana-docs/nana-doxy/d1/de0/audio_player_8cpp-example.html)  
```cpp
#include <nana/gui/wvl.hpp>
#include <nana/gui/widgets/button.hpp>
#include <nana/audio/player.hpp>
#include <nana/threads/pool.hpp>
int main()
{
    nana::audio::player player(STR("./audio.wav"));
    nana::threads::pool pool(1); //Only 1 thread.
    using namespace nana;
    form fm;
    button btn(fm, nana::rectangle(10, 10, 100, 24));
    btn.caption(STR("Play the audio"));
    //C++11
    btn.events().click(pool_push(pool, [&]()
                           {
                               player.play();
                           }));
    fm.show();
    exec();
}
```

or [simple:octocat:](http://qpcr4vir.github.io/nana-docs/nana-doxy/d4/dc3/audio_player_simple_8cpp-example.html)  

```cpp
#include <nana/audio/player.hpp>
int main()
{
    nana::audio::player player(STR("./audio.wav"));
   
    player.play();  //Play the audio, it waits (blocks) until the audio is finished.
}
``` 

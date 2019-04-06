# spinbox

![](https://camo.githubusercontent.com/4291e6f8e7bb4e8109ee35242457b7980a5db60c/687474703a2f2f7777772e6e616e6170726f2e6f72672f656e2d75732f646f63756d656e746174696f6e2f776964676574732f696d616765732f67726f75705f776964676574732e706e67)

[Doxygen description](http://qpcr4vir.github.io/nana-doxy/html/d7/d43/classnana_1_1spinbox.html)

Spinbox is a widget that allows a user to choose a value in the specified range. It supports a group of integers, doubles or texts.

```cpp
#include <nana/gui.hpp>
#include <nana/gui/widgets/spinbox.hpp>

int main()
{
    using namespace nana;

    form fm;
    spinbox spbox(fm, rectangle{10, 10, 100, 30});
    spbox.range(0, 100, 1); //Set the range of integers

    fm.show();
    exec();
}
```
There are 4 overloaded functions for the member function `spinbox::range`, they determine the value type of the input.
```cpp
/// Sets the numeric spin values and step.
void range(int begin, int last, int step);
void range(double begin, double last, double step);

/// Sets the string spin values.
void range(std::initializer_list<std::string> steps_utf8);
void range(std::initializer_list<std::wstring> steps);
```
# form

### Usage

```C++
class cModel;

/// The GUI class interacts with the user
class cGUI : public nana::form
{
public:
    /** CTOR
        @param[in] model reference to model we are providing user interface for
    */
    cGUI(
        cModel& model )
    : myModel( model )
    {
        show();
    }

private:
    cModel& myModel;
};

class cModel
{
   ...
};

int main()
{
    // construct application model
    cModel model;

    // construct GUI for model
    cGUI GUI( model );

    // off we go!
    nana::exec();
}
```

A [minimal example](https://github.com/JamesBremner/nana_model_gui) showing how this can be filled in for an application that will run and display some widgets.
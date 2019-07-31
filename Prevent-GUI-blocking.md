An old example. 
This example come from: 
https://nanaproject.wordpress.com/2011/06/11/a-method-to-prevent-ui-from-blocking-while-busy/
and originally used a very old version of nana: 0.1.12. Now it need nana 1.7.2.


## A Method to prevent UI from blocking while busy  
The GUI of Nana C++ Library (0.1.12 or later) is designed to save developers from the difficulties of threading, however, no UI framework will ever be able to provide a single-threaded solution for every sort of problem.

Most respondence to user interactions in events are finished immediately, and does not affect the responsiveness of the UI. The Nana C++ Library event model deals with events in sequence; this means the next event will be processed after current event is finished.

Consider the following example:

    
    // need nana 1.7.2
    #include <iostream>
    
    #include <nana/gui.hpp>
    #include <nana/gui/widgets/button.hpp>
    #include <nana/system/platform.hpp>
    #include <nana/gui/widgets/progress.hpp>
    
    class example : public nana::form
    {
    private:
        bool            working_   { false };
        nana::button    btn_start_ { *this, nana::rectangle( 10, 10, 100, 20)};
        nana::button    btn_cancel_{ *this, nana::rectangle(120, 10, 100, 20)};
        nana::progress  prog_      { *this, nana::rectangle( 10, 40, 280, 20)};
    
    public:
        example()
        {
            caption("Not prevent blocking");
            btn_start_.caption("Start");
            btn_start_.events().click([this]() {_m_start(); });
    
            btn_cancel_.caption("Cancel");
            btn_cancel_.events().click([this]() { _m_cancel(); });
        }
    private:
        void _m_start()
        {
            working_ = true;
            btn_start_.enabled(false);
            int amount = 10;
            prog_.amount(amount);
            for (int i = 0; i < amount && working_; ++i)  // amount s working
            {
                nana::system::sleep(1000); // 1 sec., a long-running simulation
                prog_.value(i + 1);        // why not refresh  ???
                std::cout << i;
            }
            btn_start_.enabled(true);
        }
        void _m_cancel() { working_ = false; }
    };
    
    int main()
    {
        example ex;
        ex.show();
        nana::exec();
        return 0;
    }


This simple application simulates a long-running operation, and designed a button for start 
and a button for cancel the work. However, it is not difficult to imagine, `_m_start()` spends 
a long time to run while click the "Start" button, it does affect the responsiveness of the UI. 
The "Cancel" button does not work until the work is finish, only thing you can do is just wait.

![](https://github.com/qPCR4vir/nana-docs/blob/master/source/long-running.jpg)

Usually, the answer to handle the long-running operation in a separate thread, leaving the UI thread free to respond to user interface. When the long-running opertion is complete, it can report its result back to the UI thread for display.

Consider the following solution:

    // need nana 1.7.2
    #include <iostream>
    
    #include <nana/gui.hpp>
    #include <nana/gui/widgets/button.hpp>
    #include <nana/system/platform.hpp>
    #include <nana/gui/widgets/progress.hpp>
    #include <nana/threads/pool.hpp>
    
    class example : public nana::form
    {
    private:
        bool            working_   { false };
        nana::button    btn_start_ { *this, nana::rectangle( 10, 10, 100, 20)};
        nana::button    btn_cancel_{ *this, nana::rectangle(120, 10, 100, 20)};
        nana::progress  prog_      { *this, nana::rectangle( 10, 40, 280, 20)};
        nana::threads::pool pool_;
    
    public:
        example()
        {
            caption("Prevent blocking");
            btn_start_.caption("Start");
            btn_start_.events().click(nana::threads::pool_push(pool_, *this, &example::_m_start));
    
            btn_cancel_.caption("Cancel");
            btn_cancel_.events().click([this]() { _m_cancel(); });
    
            this->events().unload([this]() { _m_cancel(); });
        }
    private:
        void _m_start()
        {
            working_ = true;
            btn_start_.enabled(false);
            int amount = 10;
            prog_.amount(amount);
            for (int i = 0; i < amount && working_; ++i)  // amount s working
            {
                nana::system::sleep(1000); // 1 sec., a long-running simulation
                prog_.value(i + 1);
                std::cout << i;
            }
            btn_start_.enabled(true);
        }
        void _m_cancel() { working_ = false; }
    };
    
    int main()
    {
        example ex;
        ex.show();
        nana::exec();
        return 0;
    }
    

![](https://github.com/qPCR4vir/nana-docs/blob/master/source/long-running2.jpg)

The Nana C++ Library provides a threadpool class. To solve this problem, threadpool can be used to help the developer get rid of thread management, such as: thread creation, waiting for a thread to finish, and so on. Compare these two pieces of code, they are very similar, but the most important difference between these two pieces of code is `_m_start()` is dispatched to the threadpool and executed in a background thread. The UI thread is not blocking, so it is free to accept new events.

There is a function named pool_push, it creates a pool_pusher function object to push the `_m_start()` into threadpool. Registering the pool_pusher function object as a button event, the pool_pusher function object will be called to push the `_m_start()` as a task into threadpool while clicking on the button.

In this version, the form makes an unload event also calling `_m_cancel()`, when closes the form, the application drops the rest of operations. But there is one question need to be answered, when the long-running operation is working, closing the form will closes the buttons and progressbar, and at the same time, the long-running operation is not finish synchronous, will crash the application when long-running operation calls methods of button and progressbar after closing the form? The anwser is YES, but the code above avoid the destruction of button and progressbar before the finish of `_m_start()`, the threadpool is defined following buttons and progressbar, this means the threadpool is destructed before the button and the progressbar, when destruct the threadpool, it waits until all worker thread is finish.

Handling a blocking operation with a background thread.

A long time blocking operation is usually uncancellable and not able to get the progress of process. In this situation, application usually updates UI to indicate it is working.

    // need nana 1.7.2
    #include <iostream>
    
    #include <nana/gui.hpp>
    #include <nana/gui/widgets/button.hpp>
    #include <nana/system/platform.hpp>
    #include <nana/gui/widgets/progress.hpp>
    #include <nana/threads/pool.hpp>
    
    class example : public nana::form
    {
    private:
        bool            working_   { false };
        nana::button    btn_start_ { *this, nana::rectangle( 10, 10, 100, 20)};
        nana::progress  prog_      { *this, nana::rectangle( 10, 40, 280, 20)};
        nana::threads::pool pool_;
    
    public:
        example()
        {
            caption("Prevent blocking");
            btn_start_.caption("Start");
            btn_start_.events().click(nana::threads::pool_push(pool_, *this, &example::_m_start));
            btn_start_.events().click(nana::threads::pool_push(pool_, *this, &example::_m_ui_update));
    
            this->events().unload([this](const nana::arg_unload& ei) { _m_cancel(ei); });
        }
    private:
        void _m_start()
        {
            btn_start_.enabled(false);
            nana::system::sleep(1000); // 1 sec., a long-running simulation
            btn_start_.enabled(true);
        }
        void _m_ui_update()
        {
            while(!btn_start_.enabled())
            {
                prog_.inc();
                nana::system::sleep(100);
            }
        }
        void _m_cancel(const nana::arg_unload& ei)
        {
            if(!btn_start_.enabled())
                ei.cancel = true;
        }
    };
    
    int main()
    {
        example ex;
        ex.show();
        nana::exec();
        return 0;
    }
    

![](https://github.com/qPCR4vir/nana-docs/blob/master/source/long-running3.jpg)


When click on the start button, application pushs `_m_start()` and `_m_ui_update()` into threadpool. It is very easy!

	




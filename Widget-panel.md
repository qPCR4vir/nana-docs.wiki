# panel

This should be the simplest thing in the world.  But there is a pointless and annoying complication - you have to specify true or false in the constructor.  It doesn't matter what you specify, but you cannot leave it out and you need to remember which you chose in the rest of your code.   Aaaargh!!!

    nana::panel<true> myPanel( fm );
    nana::label myLabel( myPanel );

    // position label in panel
    myLabel.move( { 10,10, 100, 25 } )
    // position the panel, label moves along with it
    myPanel.move( {10,10,200,50} }

    


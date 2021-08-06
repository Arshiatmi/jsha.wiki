pageController Is An Object To Control The Page. It's Useful Sometime !

Way To Use : 

    var page = new pageController();
    page.[function]();

***
Functions And Methods Are Here : 

### changeOpacity( percent [ How Many Percent You Wanted To Set Opacity ? ] )

&nbsp;&nbsp;&nbsp;&nbsp;Set Page Opacity To Something. Its Useful For Creating A Menu !

***

### changeElementOpacity( id [ id Of The HTML Element ] , percent [ How Many Percent You Wanted To Set Opacity ? ] )

&nbsp;&nbsp;&nbsp;&nbsp;Set Opacity Of An Element Of Page.

***
### changeElementsOpacity( name [ name Of Elements ] , percent [ How Many Percent You Wanted To Set Opacity ? ] )

&nbsp;&nbsp;&nbsp;&nbsp;Set Opacity To Some Elements Of The Page.

***
### getMiddleWidth(  )

&nbsp;&nbsp;&nbsp;&nbsp;Get Middle Of The Page ( X )
***
### getMiddleHeight(  )

&nbsp;&nbsp;&nbsp;&nbsp;Get Middle Of The Page ( Y )
***
## Properties

You Can Access To The Page Width Like That : 

    [object].pageWidth

And You Can Access To The Page Height Like That : 

    [object].pageHeight

***
 Example : 

    var page = new pageController();
    page.changeOpacity(20);
    function change(){
        if(page.getOpacity() != 100){
            page.changeOpacity(page.getOpacity() + 1);
        }
        else{
            clearInterval(ival);
        }
    }
    var ival = setInterval(change,10);
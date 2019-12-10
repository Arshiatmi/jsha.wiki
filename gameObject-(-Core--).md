There Is Core And Power Of The Framework ! All Commands Are Easier Here ! You Can Create A gameObject With Giving Id Of The Element Then You Have All Commands !


***
Way To Use : 

    var player = new gameObject("player");
    player.[function]();
***

All Functions Are Here : 

### moveX( x [ Count Of Pixels ] )

&nbsp;&nbsp;&nbsp;&nbsp; Move The Game Object In x Pixels ( Horizontal ) .
***
### moveY( y [ Count Of Pixels ] )

&nbsp;&nbsp;&nbsp;&nbsp; Move The Game Object In y Pixels ( Vertical ) .
***
### collisionTo( obj1 [ The HTML Object ] )

&nbsp;&nbsp;&nbsp;&nbsp; Checks If There Is A Collision To Target Object Or Not .
***
### getLocation( )

&nbsp;&nbsp;&nbsp;&nbsp; Return A JSON Object Contains x And y Of The gameObject .
***
### setImg( src [ The Image Source ] )

&nbsp;&nbsp;&nbsp;&nbsp; Set The gameObject src .
***
### remove( )

&nbsp;&nbsp;&nbsp;&nbsp; Remove The Element .
***
### x( )

&nbsp;&nbsp;&nbsp;&nbsp; Returns The Object x .
***
### y( )

&nbsp;&nbsp;&nbsp;&nbsp; Returns The Object y .
***
### setX( x [ The Target X ] )

&nbsp;&nbsp;&nbsp;&nbsp; Set The gameObject X to x .
***
### setY( y [ The Target Y ] )

&nbsp;&nbsp;&nbsp;&nbsp; Set The gameObject Y to y .
***
### setL( x [ The Target X ] , y [ The Target Y ] )

&nbsp;&nbsp;&nbsp;&nbsp; Set The gameObject Y to y And X To x .
***
### getDirection( obj1 [ The HTML Object ] )

&nbsp;&nbsp;&nbsp;&nbsp; Acts Like[That](https://github.com/Arshiatmi/jsha/wiki/Commands#getdirection-obj1--the-html-object---obj2--the-html-object--) .
***
### getDirectionS( obj1 [ The HTML Object ] )

&nbsp;&nbsp;&nbsp;&nbsp; Acts Like [That](https://github.com/Arshiatmi/jsha/wiki/Commands#getdirections-obj1--the-html-object---obj2--the-html-object--) .
***
### getDirectionG( obj1 [ The HTML Object ] )

&nbsp;&nbsp;&nbsp;&nbsp; Acts Like [That](https://github.com/Arshiatmi/jsha/wiki/Commands#getdirectiong-obj1--the-html-object---obj2--the-html-object--) .
***
Some Useful Methods And Variables Are In This Example : 

    var a = new gameObject("player");
    var b = new gameObject("enemy");
    if(a.collisionTo(b.object)){
        print("Enemy Down !");
    }

***
**You Can Access To The Html Object Like That :**

    var a = new gameObject("test");
    ->a.object

**You Can Find If Object Is gameObject Like That :**

    var a = new gameObject("test");
    ->a.type // If Returns "gameObject" , That's It ! Else Its An Html Object ! ( Or Something Else ... )
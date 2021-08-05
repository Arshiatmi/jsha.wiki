There Is Lots Of Commands For You !

***

### print(str [ An String That You Want To Log ] )

&nbsp;&nbsp;&nbsp;&nbsp;Equals console.log(str) Command ! Example :

&nbsp;&nbsp;&nbsp;&nbsp;`print("This Is A Test Log !")`

&nbsp;&nbsp;&nbsp;&nbsp;Output On Browser Console : 

&nbsp;&nbsp;&nbsp;&nbsp;`This Is A Test Log !`
***

### $(id [ id Of Element That You Want To Find ] )

&nbsp;&nbsp;&nbsp;&nbsp;Returns The Object With Your Specific HTML ID. Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`$("test")`

&nbsp;&nbsp;&nbsp;&nbsp;Returns : 

&nbsp;&nbsp;&nbsp;&nbsp;`<div id='test' ... > ... </div>`

***
### _( name [ Name Of Elements That You Want To Find ] )

&nbsp;&nbsp;&nbsp;&nbsp;Returns All Of The Objects With Your Specific HTML Name.Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`_("test")`

&nbsp;&nbsp;&nbsp;&nbsp;For Example Returns : 

&nbsp;&nbsp;&nbsp;&nbsp;`Node List [2]`

***
### collision( obj1 [ The Html Object ] ,obj2 [ The Html Object ] )

&nbsp;&nbsp;&nbsp;&nbsp;Check If Two Objects Have Collision Or Not In The Page. Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`collision($("test"),$("test2"))`

&nbsp;&nbsp;&nbsp;&nbsp;For Example Returns : 

&nbsp;&nbsp;&nbsp;&nbsp;`true`

***
### setInMiddle( object ( gameObject Or boardObject ) )

&nbsp;&nbsp;&nbsp;&nbsp;You Can Set A gameObject Or boardObject At Middle Of Your Screen !
***

### setImg( obj1 [The Html Object(Img Tag)] , img [Image Source] )

&nbsp;&nbsp;&nbsp;&nbsp;Set Image Source Of An Img Tag To (img) {What You Send Here}. Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`setImg($("test"),"./test.jpg")`

&nbsp;&nbsp;&nbsp;&nbsp;Returns Nothing But Image Of (test) Changed !
***
### sendEvent( which_event [ The Event That You Want To Send ] , func [ The Function That Runs When Event Called ] , id = "")

&nbsp;&nbsp;&nbsp;&nbsp;Send An Event To All Of The Body. For Example If Your Event Is Key And You Didnt Gave An Id Event Will Be Happend In All Of Page. Means Everywhere In Page Clicked This Function Should Run. If You Want To Send To An Element You Can Give ID At The Last Argument Else You Can Leave It Empty. Example : 

    sendEvent("keypress",myFunc)
    function myFunc(event){
        print(event.key)
    }

&nbsp;&nbsp;&nbsp;&nbsp;For Example Output In Browser Console Is : 

    a
    w
    e
    r
    f
    s
***
### randInt( to = 10 )

&nbsp;&nbsp;&nbsp;&nbsp;Gives You A Random Number Between 1 and 10. If You Want More You Can Set First Argument To Something Else. Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`randInt(12)`

&nbsp;&nbsp;&nbsp;&nbsp;For Example Returns : 

&nbsp;&nbsp;&nbsp;&nbsp;`8`
***
### moveX( obj1 [ The Html Object ] , how_many [ How Many Pixels You Want To Move ? Example 10 Or -10 ] )

&nbsp;&nbsp;&nbsp;&nbsp;It Will Move An Object In Body (Just X Or Horizontal). Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`moveX($("test"),20)`

&nbsp;&nbsp;&nbsp;&nbsp;Nothing Returns But The (test) Object Moved In 20px In Horizontal.
   
&nbsp;&nbsp;&nbsp;&nbsp;**Notice : You Have To Use init(id) Before Using This Command.**
***
### moveY( obj1 [ The Html Object ] , how_many [ How Many Pixels You Want To Move ? Example 10 Or -10 ] )

&nbsp;&nbsp;&nbsp;&nbsp;It Will Move An Object In Body (Just Y Or Vertical). Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`moveY($("test"),20)`

&nbsp;&nbsp;&nbsp;&nbsp;Nothing Returns But The (test) Object Moved In 20px In Vertical.
   
&nbsp;&nbsp;&nbsp;&nbsp;**Notice : You Have To Use init(id) Before Using This Command.**
***
### setX( obj1 [ The Html Object ] , how_many [ What X You Wanted To Set To This Element ? ] )

&nbsp;&nbsp;&nbsp;&nbsp;It Will Set An Object's X In Body. Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`setX($("test"),20)`

&nbsp;&nbsp;&nbsp;&nbsp;Nothing Returns But The (test) Object X Now Is 20px .
   
&nbsp;&nbsp;&nbsp;&nbsp;**Notice : You Have To Use init(id) Before Using This Command.**
***
### setY( obj1 [ The Html Object ] , how_many [ What Y You Wanted To Set To This Element ? ] )

&nbsp;&nbsp;&nbsp;&nbsp;It Will Set An Object's Y In Body. Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`setY($("test"),20)`

&nbsp;&nbsp;&nbsp;&nbsp;Nothing Returns But The (test) Object Y Now Is 20px .
   
&nbsp;&nbsp;&nbsp;&nbsp;**Notice : You Have To Use init(id) Before Using This Command.**
***
### setL( obj1 [ The Html Object ] , x [ X Of Element In Page ] , y [ Y Of Element In Page ] )

&nbsp;&nbsp;&nbsp;&nbsp;It Will Set Location Of An Element In Body. Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`setL($("test"),20,30)`

&nbsp;&nbsp;&nbsp;&nbsp;Nothing Returns But The (test) Object X Now Is 20px And Y Is 30px .
   
&nbsp;&nbsp;&nbsp;&nbsp;**Notice : You Have To Use init(id) Before Using This Command.**
***
### remove( obj1 [ The Html Object ] )

&nbsp;&nbsp;&nbsp;&nbsp;Remove An Object From The Page . Example : 

&nbsp;&nbsp;&nbsp;&nbsp;`remove($("test"))`

&nbsp;&nbsp;&nbsp;&nbsp;Nothing Returns But The (test) Object Is Removed From The Screen .
***
### getDirection( obj1 [ The Html Object ] , obj2 [ The Html Object ] )
&nbsp;&nbsp;&nbsp;&nbsp;It Will Return A JSON Object That Contains X and Y . Calculated Like That :

       {x : (x2 - x1), y : (y2 - y1)}

&nbsp;&nbsp;&nbsp;&nbsp;Means Distance Between Two Object.

***
### getDirectionS( obj1 [ The Html Object ] , obj2 [ The Html Object ] )
&nbsp;&nbsp;&nbsp;&nbsp;It Will Return An String That Contains Direction . Example :

       "U"

&nbsp;&nbsp;&nbsp;&nbsp;That Means Up. All Directions Are Here : 
```
U : UP
D : DOWN
L : LEFT
R : RIGHT
UR : UP-RIGHT
DR : DOWN-RIGHT
UL : UP-LEFT
DL : DOWN-LEFT
```
***
### getDirectionG( obj1 [ The Html Object ] , obj2 [ The Html Object ] )
&nbsp;&nbsp;&nbsp;&nbsp;It Will Return An String That Contains Geographical Direction . Example :

       "N"

&nbsp;&nbsp;&nbsp;&nbsp;That Means North. All Geographical Directions Are Here : 
```
N : NORTH
S : SOUTH
E : EAST
W : WEST
NE : NORTH-EAST
SE : SOUTH-EAST
NW : NORTH-WEST
SW : SOUTH-WEST
```
***
### getLocation( obj1 [ The Html Object ] )

&nbsp;&nbsp;&nbsp;&nbsp;Returns A JSON Object Contains X and Y Of Object In Body.

&nbsp;&nbsp;&nbsp;&nbsp; Example : ` { x: "12", y: "200" } `
***
### playAudio( Source [ The Audio Source ] )

&nbsp;&nbsp;&nbsp;&nbsp;Play The Source That You Gave. ( Because Of Some Rules You Cant Play It Auto And You Have To Do It After One Event. For Example When Key 'a' Pressed !
***
### pourX( obj, how_many, y )

&nbsp;&nbsp;&nbsp;&nbsp;This Is Dopest Thing That I Personally Love ! You Can pour a jshaObject In Screen As Many As You Want And In Specific y Of Page. ( y Is Distance To Up Of Page ).You Can Run Like `pourX(enemy,10,100)`. It Will Make 10 Enemies With 100px Distance From up In Equal Distance Between Them ! You Can See Example Of This Thing In [Quick Start](https://github.com/Arshiatmi/jsha/wiki/Quick-Start).

***
### collision( obj1, obj2 )

&nbsp;&nbsp;&nbsp;&nbsp;You Can Check That If 2 Objects Have Collision Or Not. Objects Must Be Simple HTML Objects ( Like document.getElementById("id") object ) .

***
### sleep( ms )

&nbsp;&nbsp;&nbsp;&nbsp;This Function Just Works On async Functions And You Need To Run This Function Like `await sleep(1000);` That Will Wait 1 Second.

***
### setInMiddle( obj1 )

&nbsp;&nbsp;&nbsp;&nbsp;Set X And Y Of The Object To Middle Of Page. This Should Be gameObject Or a boardObject.
***
### getMiddle( obj, mode )

&nbsp;&nbsp;&nbsp;&nbsp;obj Must Be gameObject, boardObject Or A Simple HTML Object. It Will Return Center Of object If mode is "object" And It Will Return Center Of Page Depends On Object If Mode Is "page". Data That Return Is an Array Like [width,height].
***
### collisionCheck( mainobject,name,func )

&nbsp;&nbsp;&nbsp;&nbsp;mainobject Must Be Id Of An Object That You Want To Check. name Must Be name Of Object That You Want To Check If Its collisions To Anything Else And func Is Function That Will Be Execute If a collision Happend.
***
### restart(  )

&nbsp;&nbsp;&nbsp;&nbsp;Just Restart The Game. ( Refresh Page )

***
### setTreshold( object_name, func, x, y )

&nbsp;&nbsp;&nbsp;&nbsp;This Will Set A Treshold That When An Object Pass From An Specific Are, Something Happend.object_name Must Be The name Of Objects, For Example "bullets". func Must Be The Function That Will Run When Conditions Are True. x And y Must Be An Array Like [min,max]. Default func Is remove That removes Objects And x And y Defaults Are [0,maxOfScreen].

***
### checkXO(board)

&nbsp;&nbsp;&nbsp;&nbsp;This Function Is A Function That Checks If X Wins Or O Wins In A boardObject.
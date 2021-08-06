There Is a animation Object That You Can Make Some animation With A Sequense Here.


***
Way To Use : 

    var anim = new a animation(object,sequense,delay,name);
    anim.[function]();

object Must Be gameObject. sequense Is A list Of "src"s That Should Be Change In Animation.delay Is delay Between Changing srcs And name Is Just name Of Animation.
***

All Methods Are Here : 

### play(  )

&nbsp;&nbsp;&nbsp;&nbsp;Start To Play In Sequense.
***
### stop(  )

&nbsp;&nbsp;&nbsp;&nbsp;Stop The Sequense.
***

Example : 
```
var player = new gameObject("player");
var sequense = ["./walking1.png","./walking2.png","./walking3.png","./walking4.png","./walking5.png"];
var anim = new animation(player, sequense, 500, "walk");
var keys = new keyController();
keys.addKey("d",function(){anim.play();player.moveX(50)});
keys.control();
```

This Code Will Animate Walking Of Player.
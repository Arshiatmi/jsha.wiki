Way To Use : 

    var controller = new keyController();
    controller.[function]();

**Notice: You Can log All Of This Functions Because They Will Return The Answer ! ( Working Or Not ! )**

***

All Functions That Available Now Are Here : 

### addKey( key [ The Key That Run Function With That ] , func [ The Function That Should Run After Pressing The Key ] )

&nbsp;&nbsp;&nbsp;&nbsp;add a Key For Control. For Example Character Should Go Left After Pressing "a" . Example Code Is : 

    // gameObject Is Core Of Jsha .
    var player = new gameObject("player");
    function goLeft(){
        player.moveX(-1);
    }
    function goRight(){
        player.moveX(1);
    }
    function goUp(){
        player.moveY(1);
    }
    function goDown(){
        player.moveY(-1);
    }
    var controller = new keyController();
    controller.addKey("a",goLeft);
    controller.addKey("d",goRight);
    controller.addKey("w",goUp);
    controller.addKey("s",goDown);
    // You Have To Set Next Line To Start Controlling 
    controller.control();

***
### control()

&nbsp;&nbsp;&nbsp;&nbsp; Control Everything That You Registered ! The Final Command After Using keyController Is That !
You Can Create Your Game Menu With This Tool !

First You Have To Create A `<div>` With Some Id That You Want . Then Use Like That : 

   var menu = new menuCreator(id); // Id Of Your Div.
   menu.[function]();

**Notice : Creating A Div Is A Reason To Be More Customized !**

***
### addOption(name [ Name And Text Of The Function That You Want To Set ] , func [ Function That Happend After Clicking On That. ] )

&nbsp;&nbsp;&nbsp;&nbsp;You Can Add An Option To Your Menu. For Example Resume Game ! Code Example Is : 

    function resume(){
        print("Game Resumed !");
    }
    function about(){
        alert("--> Created By MrArshiaHacker <--");
    }
    function exit(){
        // pageController Is A Jsha Function .
        var page = new pageController();
        page.changeOpacity(0);
    }
    var menu = new menuCreator("mainDiv");
    menu.addOption("Resume Game", resume);
    menu.addOption("About",about);
    menu.addOption("Exit",exit);

***
### removeOption( name [ The Text/Name Of The Option ] )

&nbsp;&nbsp;&nbsp;&nbsp; Removes The Target Option .

***
### addEvent( event [ The Event Name ], name [ Text/Name Of The Option ] , func [ Function That You Want To Happend After Event ] )

&nbsp;&nbsp;&nbsp;&nbsp; Add Event To The Option . For Example When mouseenter Happend, Color Should Change. Code Example Is : 

    function resume(){
        print("Game Resumed !");
    }
    function about(){
        alert("--> Created By MrArshiaHacker <--");
    }
    function exit(){
        // pageController Is A Jsha Function .
        var page = new pageController();
        page.changeOpacity(0);
    }
    function change(event){
        event.target.style.color = "red";
    }
    function change2(event){
        event.target.style.color = "black";
    }
    var menu = new menuCreator("mainDiv");
    menu.addOption("Resume Game", resume);
    menu.addOption("About",about);
    menu.addOption("Exit",exit);
    menu.addEvent("mouseenter","Resume Game",change);
    menu.addEvent("mouseleave","Resume Game",change2);
    menu.addEvent("mouseenter","About",change);
    menu.addEvent("mouseleave","About",change2);
    menu.addEvent("mouseenter","Exit",change);
    menu.addEvent("mouseleave","Exit",change2);

***
### addEventAll( event [ The Event Name ] , func [ Function That You Want To Happend After Event ] )

&nbsp;&nbsp;&nbsp;&nbsp; Add Event To All Of Options ! For Example When mouseenter Happend , Color Should Change. Code Example Is : 

    function resume(){
        print("Game Resumed !");
    }
    function about(){
        alert("--> Created By MrArshiaHacker <--");
    }
    function exit(){
        // pageController Is A Jsha Function .
        var page = new pageController();
        page.changeOpacity(0);
    }
    function change(event){
        event.target.style.color = "red";
    }
    function change2(event){
        event.target.style.color = "black";
    }
    var menu = new menuCreator("mainDiv");
    menu.addOption("Resume Game", resume);
    menu.addOption("About",about);
    menu.addOption("Exit",exit);
    menu.addEvent("mouseenter","Resume Game",change);
    menu.addEvent("mouseleave","Resume Game",change2);
    menu.addEvent("mouseenter","About",change);
    menu.addEvent("mouseleave","About",change2);
    menu.addEvent("mouseenter","Exit",change);
    menu.addEvent("mouseleave","Exit",change2);

***
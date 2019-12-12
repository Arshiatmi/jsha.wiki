Welcome To Quick Start !

***
### index.html File

    <html>
        <head>
            <title>My First Jsha Game</title>
            <script src="jsha.js"></script>
            <style>
                #myobj{
                    width: 80px;
                    height: 80px;
                }
                #fire{
                    width: 20px;
                    height: 20px;
                }
            </style>
        </head>
        <body bgcolor="black">
            <img id="myobj" src="test2.png"/>
        </body>
        <script src="index.js"></script>
    </html>

### index.js File

    let obj1 = new gameObject("myobj");
    let page = new pageController();
    let controller = new keyController();
    function moveL(){
        obj1.moveX(-10);
    }
    function moveR(){
        obj1.moveX(10);
    }
    controller.addKey("a",moveL);
    controller.addKey("d",moveR);
    controller.control();
    var mover;
    obj1.setX(page.pageWidth / 2);
    obj1.setY(page.pageHeight / 4);
    function move(){
	    let elem = document.getElementById('fire');
	    elem.style.top = parseInt(elem.style.top) - 5 + "px";
	    if(parseInt(elem.style.top) <= 2){
                elem.remove();
                clearInterval(mover);
        }
    }
    function update(event){
        let elem = document.createElement('img');
        elem.src = "test.jpg";
        elem.id = "fire";
        elem.style.top = $("myobj").style.top;
        elem.style.left = parseInt($("myobj").style.left) + 30 + "px";
        document.body.appendChild(elem);
        let fire = new gameObject('fire');
        mover = setInterval(move,5);
    }
    sendEvent("click",update);

### jsha.js File
It Is The Core File That You Have To Put It Near Other Files.

### test.jpg Picture
![Player Picture](http://s6.picofile.com/file/8381349834/test.jpg)
### test2.png Picture
![Fire Picture](http://s7.picofile.com/file/8381349884/test2.png)

### Now If You Run index.html And You Have All Of These Together, You Created Your First Game !
`<html>
<head>
<title>Offline game</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<style>
canvas {
border:1px solid #d3d3d3;
    image: url('swimming-pool(1).jpg');
}

body {
      background-image: url('swimming-pool(1).jpg');	  
}

.level
{
	height: 300px;
	width: 800px;
	margin-right: 20px;
	background-color:  blue;
	margin-top:20px;
       
</style>
</head>
<body onload="startGame()">
<script>

var myGamePiece;
var myObstacle;
var myObstacles = [];
var myScore;

function startGame() {
    myGamePiece = new component(30, 30, "red", 10, 400);
    myObstacle  = new component(15, 500, "green", 0, 500);  
    window.alert("Level 1\nAim = Score 1000\nOjective = Don't touch The Green");
    myScore = new component("30px", "Consolas", "black", 280, 40, "text");	
	myFunction();
    myGameArea.start();
}

var myGameArea = {
    canvas : document.createElement("canvas"),
    start : function() {
        this.canvas.width = 990;
        this.canvas.height = 500;
        this.context = this.canvas.getContext("2d");
        document.body.insertBefore(this.canvas, document.body.childNodes[0]);
		this.frameNo = 0;
        this.interval = setInterval(updateGameArea, 20);
        },
    clear : function() {
        this.context.clearRect(0, 0, this.canvas.width, this.canvas.height);
    },
    stop : function() {
        clearInterval(this.interval);
    }    
}

function component(width, height, color, x, y, type) {
    this.type = type;
    this.width = width;
    this.height = height;
    this.speedX = 0;
    this.speedY = 0;    
    this.x = x;
    this.y = y;    
    this.update = function() {
        ctx = myGameArea.context;
        if (this.type == "text") {
            ctx.font = this.width + " " + this.height;
            ctx.fillStyle = color;
            ctx.fillText(this.text, this.x, this.y);
        } else {
            ctx.fillStyle = color;
            ctx.fillRect(this.x, this.y, this.width, this.height);
        }
    }
    this.newPos = function() {
        this.x += this.speedX;
        this.y += this.speedY;        
    }    
    this.crashWith = function(otherobj) {
        var myleft = this.x;
        var myright = this.x + (this.width);
        var mytop = this.y;
        var mybottom = this.y + (this.height);
        var otherleft = otherobj.x;
        var otherright = otherobj.x + (otherobj.width);
        var othertop = otherobj.y;
        var otherbottom = otherobj.y + (otherobj.height);
        var crash = true;
        if ((mybottom < othertop) || (mytop > otherbottom) || (myright < otherleft) || (myleft > otherright)) {
            crash = false;
        }
        return crash;
    }
}

function updateGameArea() {
    var x, y;
    for (i = 0; i < myObstacles.length; i += 1) {
		 if (myGamePiece.crashWith(myObstacles[i])) {
            myGameArea.stop();
			location.reload();
			window.alert("Game Over !!!!!!!");
            return;
			
			
        } 
    }
    myGameArea.clear();
    myGameArea.frameNo += 1;
    if (myGameArea.frameNo == 1 || everyinterval(350)) {
        x = myGameArea.canvas.width ;
        y = myGameArea.canvas.height - 200;
        myObstacles.push(new component(60, 60, "green", 170, -170, x, y));// 1.1
		//myObstacles.push(new component(40, 60, "green", 100, -360, x, y));// 1.3
		myObstacles.push(new component(60, 60, "green", 30, -70, x, y));// 1.2
		myObstacles.push(new component(60, 60, "green", 270, -170, x, y));// 2.1
		//myObstacles.push(new component(40, 60, "green", 370, -360, x, y));// 2.3
	    myObstacles.push(new component(60, 60, "green", 420, -70, x, y)); // 2.2
	    myObstacles.push(new component(60, 60, "green", 550, -170, x, y)); // 3.1
	    //myObstacles.push(new component(40, 60, "green", 650, -360, x, y));// 3.3
	    myObstacles.push(new component(60, 60, "green", 700, -70, x, y)); // 3.2
	    myObstacles.push(new component(60, 60, "green", 790, -170, x, y)); // 4.1
	    myObstacles.push(new component(60, 60, "green", 880, -70, x, y)); // 4.2 
		//myObstacles.push(new component(40, 60, "green", 830, -170, x, y));// 4.3
		//myObstacles.push(new component(1, 500, "green", 1, 0, x, y));//LEFT side
		//myObstacles.push(new component(4, 500, "green", 989, 0, x, y));//RIGHT side
		
    }
	
	if (myGameArea.frameNo >= 1000) {
  //window.alert("Level 1 Complete");
  var x = document.getElementById('myDIV');
    x.style.display = 'block';
	myGameArea.stop();
}
	
    for (i = 0; i < myObstacles.length; i += 1) {
        myObstacles[i].y += +1;
        myObstacles[i].update();
    }
	myScore.text="SCORE: " + myGameArea.frameNo;
    myScore.update();
    myGamePiece.newPos();    
    myGamePiece.update();
}

function everyinterval(n) {
    if ((myGameArea.frameNo / n) % 1 == 0) {return true;}
    return false;
}


function everyinterval(n) {
  if ((myGameArea.frameNo / n) % 1 == 0) {return true;}
  return false;
}

function moveup() {
    myGamePiece.speedY = -1; 
}

function movedown() {
    myGamePiece.speedY = 1; 
}

function moveleft() {
    myGamePiece.speedX = -30; 
}

function moveright() {
    myGamePiece.speedX = 30; 
}

function clearmove() {
    myGamePiece.speedX = 0; 
    myGamePiece.speedY = 0; 
}


</script>

<!--<div style="text-align:center;width:480px;">
  <button onmousedown="moveup()" onmouseup="clearmove()" ontouchstart="moveup()">UP</button>
  <button onmousedown="movedown()" onmouseup="clearmove()" ontouchstart="movedown()">DOWN</button>-->
  <button onmousedown="moveleft()" onmouseup="clearmove()" ontouchstart="moveleft()">LEFT</button>
  <button onmousedown="moveright()" onmouseup="clearmove()" ontouchstart="moveright()">RIGHT</button><br></br>
  <button class="gameButton"onclick="location.reload()">restart</button><br></br>
  
  <div id="myDIV">
<button class="Level"onclick="document.location='Offline game L2.html'">Level 2</button>
</div>

<script>
function myFunction() {
  document.getElementById("myDIV").style.display = "none";
}
</script>

<!--</div>-->
   
</body>
</html>`

# Ex07 Smiley Drawing using HTML5 Canvas
## Date:08.12.2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
face.html
```
<html>
<head>
    <title>Yogesh Smiley Face</title>
    
</head>
<body>

    <h1 align="center">P.YOGESH LAKSHMAN(26009783)</h1>
    <canvas id="yogesh07" width="1000" height="800" align="center"></canvas>
    <script>
var canvas = document.getElementById("yogesh07");
var ctx = canvas.getContext("2d");
ctx.fillStyle="black";
ctx.fillRect(0,0,7000,500);

ctx.beginPath();
ctx.arc(350,250,150,0,2*Math.PI);
ctx.fillStyle="yellow";
ctx.fill();

ctx.beginPath();
ctx.arc(285,200,40,0,2*Math.PI);
ctx.fillStyle="white";
ctx.fill();
ctx.lineWidth=2;
ctx.fillStroke="black";
ctx.stroke();

ctx.beginPath();
ctx.arc(400,200,40,0,2*Math.PI);
ctx.fillStyle="white";
ctx.fill();
ctx.lineWidth=2;
ctx.fillStroke="black";
ctx.stroke();

ctx.beginPath();
ctx.arc(285,200,20,0,2*Math.PI);
ctx.fillStyle="black";
ctx.fill();

ctx.beginPath();
ctx.arc(400,200,20,0,2*Math.PI)
ctx.fillStyle="black";
ctx.fill();

ctx.beginPath();
ctx.arc(350,300,70,0,Math.PI);
ctx.fillStyle="red";
ctx.fill();
ctx.fillStroke="black";
ctx.stroke();

ctx.beginPath();
ctx.font='30px bold arial';
ctx.fillText("YOGESH LAKSHMAN.P(26009783)",250,430);

    </script>
</body>
</html>
```



## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.

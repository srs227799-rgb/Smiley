# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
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

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Drawing Application</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="container">
        <h1>Drawing Application</h1>

        <div class="toolbar">

            <label>Shape:</label>
            <select id="shape">
                <option value="freehand">Freehand</option>
                <option value="line">Line</option>
                <option value="rectangle">Rectangle</option>
                <option value="circle">Circle</option>
            </select>

            <label>Color:</label>
            <input type="color" id="color" value="#000000">

            <label>Brush Size:</label>
            <input type="range" id="size" min="1" max="30" value="5">

            <button id="eraser">Eraser</button>
            <button id="clear">Clear Canvas</button>

        </div>

        <canvas id="canvas" width="900" height="500"></canvas>

        <p>Choose a shape and start drawing!</p>
    </div>

    <script src="script.js"></script>
</body>
</html>

## OUTPUT



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.

# Ex07 Smiley Drawing using HTML5 Canvas
## Name: YUVARAJ C
## Ref no.: 26012582
## Date: 07/12/2026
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
```

<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing Application</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background: linear-gradient(135deg, #89f7fe, #66a6ff);
            margin: 0;
            padding: 20px;
        }

        h1 {
            color: #222;
        }

        .container {
            background: white;
            width: 80%;
            max-width: 750px;
            margin: auto;
            padding: 20px;
            border-radius: 15px;
            box-shadow: 0 5px 15px #555;
        }

        canvas {
            background: white;
            border: 3px solid #333;
            border-radius: 10px;
            cursor: crosshair;
            width: 100%;
            max-width: 600px;
            touch-action: none;
        }

        .tools {
            margin: 15px;
        }

        button {
            padding: 10px 15px;
            margin: 5px;
            border: none;
            border-radius: 8px;
            background: #2575fc;
            color: white;
            cursor: pointer;
            font-size: 15px;
        }

        button:hover {
            background: #174bb5;
        }

        input {
            margin: 8px;
        }
    </style>
</head>

<body>

<div class="container">

    <h1>😊 Smiley Drawing Application</h1>
    <p>Draw anything you like on the canvas!</p>

    <div class="tools">

        <label>Choose Color:</label>
        <input type="color" id="color" value="#000000">

        <label>Brush Size:</label>
        <input type="range" id="size"
               min="1" max="30" value="5">

        <br>

        <button onclick="setEraser()">Eraser</button>
        <button onclick="drawSmiley()">Draw Smiley 😊</button>
        <button onclick="clearCanvas()">Clear Canvas</button>

    </div>

    <canvas id="canvas" width="600" height="400"></canvas>

</div>

<script>

    const canvas = document.getElementById("canvas");
    const ctx = canvas.getContext("2d");

    let drawing = false;
    let color = document.getElementById("color");
    let size = document.getElementById("size");

    function getPosition(e) {
        const rect = canvas.getBoundingClientRect();

        return {
            x: (e.clientX - rect.left) * canvas.width / rect.width,
            y: (e.clientY - rect.top) * canvas.height / rect.height
        };
    }

    canvas.addEventListener("pointerdown", function(e) {
        drawing = true;
        canvas.setPointerCapture(e.pointerId);

        const pos = getPosition(e);
        ctx.beginPath();
        ctx.moveTo(pos.x, pos.y);
    });

    canvas.addEventListener("pointermove", function(e) {
        if (!drawing) return;

        const pos = getPosition(e);

        ctx.lineWidth = size.value;
        ctx.lineCap = "round";
        ctx.strokeStyle = color.value;

        ctx.lineTo(pos.x, pos.y);
        ctx.stroke();
    });

    canvas.addEventListener("pointerup", function() {
        drawing = false;
        ctx.beginPath();
    });

    canvas.addEventListener("pointercancel", function() {
        drawing = false;
        ctx.beginPath();
    });

    function setEraser() {
        color.value = "#ffffff";
    }

    function clearCanvas() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
    }

    function drawSmiley() {

        ctx.beginPath();

        // Face
        ctx.arc(300, 200, 100, 0, Math.PI * 2);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.strokeStyle = "black";
        ctx.lineWidth = 4;
        ctx.stroke();

        // Left Eye
        ctx.beginPath();
        ctx.arc(265, 170, 10, 0, Math.PI * 2);
        ctx.fillStyle = "black";
        ctx.fill();

        // Right Eye
        ctx.beginPath();
        ctx.arc(335, 170, 10, 0, Math.PI * 2);
        ctx.fill();

        // Smile
        ctx.beginPath();
        ctx.arc(300, 195, 50, 0, Math.PI);
        ctx.strokeStyle = "black";
        ctx.lineWidth = 5;
        ctx.stroke();
    }

</script>

</body>
</html>

```


## OUTPUT

![alt text](<Screenshot 2026-12-07 181521.png>)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.

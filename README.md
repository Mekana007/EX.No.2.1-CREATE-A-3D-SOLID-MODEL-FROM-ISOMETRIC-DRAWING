# EX.No.2.1 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING

## Date: 02-12-2026

## AIM

To create a 3Dmodel from the given isometric drawing using fusion 360 tool.

## REQUIREMENTS

1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

## PROCEDURE

### STEP 1: Create a new sketch

Open Fusion 360 and start a new design. Select Create Sketch and choose the Front (XZ) plane.

![Create Sketch](createsketch.png)

### STEP 2: Draw the rectangular base

Select the Center Rectangle tool and draw a rectangle from the origin. Set the width to 100 mm and the height to 60 mm.

![Rectangle Tool](createsketchrec.png)

### STEP 3: Create the camera body

Click on Finish Sketch and select the Extrude tool. Extrude the rectangular profile to a thickness of 30 mm to form the main body of the camera.

![Finish Sketch](finish%20sketch.png)

![Extrude Tool](createsol.png)

### STEP 4: Draw the circular projection

Create a new sketch on the front surface of the rectangular block. Using the Center Diameter Circle tool, draw a circle of diameter 50 mm at the centre of the face.

![Circle Tool](createsketchcir.png)

### STEP 5: Extrude the circular profile

Finish the sketch and select the circular profile. Extrude it outward by 20 mm using the Join operation to form the lens portion of the camera.

![Extrude Settings](extrude.png)

### STEP 6: Create the top buttons

Select the top surface of the camera body and create a new sketch. Draw a small rectangle on one side and a circle on the other side. Extrude both shapes to the required height.

### STEP 7: Create the raised middle section

Draw the required profile between the two buttons and extrude it. Shape the front portion to obtain the sloping surface shown in the given model.

![Modify Tools](modify.png)

### STEP 8: Check the completed model

Use the Measure option under Inspect to check the dimensions of the model. View the completed camera model in isometric view.

![Inspect Tool](inspect.png)

### STEP 9: Create the engineering drawing

Open the Design dropdown and select Drawing from Design.

![Drawing Mode](design.png)

Select ISO standard, millimetres as the unit and A3 as the sheet size.

![Create Drawing](createdesign.png)

### STEP 10: Complete the drawing

Place the required orthographic and isometric views on the drawing sheet. Add the dimensions and fill in the title block details. Save the completed drawing.

## INPUT

![Given Isometric Drawing](https://user-images.githubusercontent.com/113594316/198495472-9a69edb1-f0c6-470c-b9ae-fe282fa6a678.png)

## OUTPUT

### 3D SOLID MODEL

![Camera 3D Model](Screenshot%202026-12-02%20160603.png)

### ENGINEERING DRAWING

![Final Engineering Drawing](Technical%20Drawing%20with%20Corrected%20%C3%9850%20Dimension.png)

## RESULT:

Thus, the 3D model is created from given isometric drawing.

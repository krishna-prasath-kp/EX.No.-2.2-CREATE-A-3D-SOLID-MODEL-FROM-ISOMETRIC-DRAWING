@@ -1,112 +1,54 @@
# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :
# **EX 2.2: CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING**

## AIM: 
## **AIM**

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 
To create a 3D model from the given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
## **REQUIREMENTS**

1. Autodesk Fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## STEP-2:  Select the Sketch Plane
 Select the TOP (XY) Plane

## STEP-3: Create a Sketch 
1.  Select Sketch > Rectangle > Center Rectangle.
2.  Now hover over the origin (center) of the sketch. You should see the cursor snap to this location.
3.  Click once to begin placing the rectangle.
4.  Type the Tab button and enter the values 56 mm and 18mm for the width and height respectively.
5.  Select Sketch > Arc > Center point arc.
6.  Click again to place the value (Both end of the sketch). You should see the cursor snap to this location
7.  Type the Tab button and enter the values R 18mm
8.  Select Sketch > circle > Center point circle.
9.  Click again to place the value (Both side of the sketch). You should see the cursor snap to this location
10. Type the Tab button and enter the values dia 16mm
11. Click again to place the sketch.
12. Click Finish Sketch after completing.

## STEP-4: Extrude Sketch in XY Plane
1.	Select Extrude.
2.	Select the sketch.
3.	Click again to place the value.
4.	Type in the value of 8mm. 
5.	Press ENTER to accept the value.

## STEP-5:  Start the sketch command
   Select Sketch > Create Sketch.

## STEP-6: Select the Sketch Plane
	Select the TOP SURFACE of the 3D block 

## STEP-7: Create a RECTANGLE 
1.	Select Sketch > RECTANGLE  > CENTER RECTANGLE.
2.	Now hover over the origin (center) of the sketch. You should see the cursor snap to this location.
3.	Click once to begin placing the RECTANGLE.
4.	Type the Tab button and enter the values 40mm and 10mm for the width and height respectively
5.	Click again to place the RECTANGLE.
6.	Click Finish Sketch after completing.

## STEP-8:  Extrude RECTANGLE 
1.	Select Extrude.
2.	Select the Rectangle sketch.
3.	Click again to place the value.
4.	Type in the value of 32mm. 
5.	Press ENTER to accept the value.

## STEP-9: Create a TRIANGLE 
1.	Select Sketch > TRIANGLE > CENTER TRIANGLE .
2.	Now hover over the origin (center) of the sketch. You should see the cursor snap to this location.
3.	Click once to begin placing the TRIANGLE.
4.	Type the Tab button and enter the values 32mm and 12mm for the width and height respectively
5.	Click again to place the TRIANGLE.
6.	Click Finish Sketch after completing.

## STEP-10:  Extrude TRIANGLE
1.	Select Extrude.
2.	Select the TRIANGLE sketch.
3.	Click again to place the value.
4.	Type in the value of 6mm in both direction option. 
5.	Press ENTER to accept the value.

## STEP-11: Create a PENTAGON 
1.	Select Sketch > polygon > circumscribed polygon.
2.	Now hover over the origin (center) of the sketch. You should see the cursor snap to this location.
3.	Click once to begin placing the polygon.
4.	Type the Tab button and enter the values 40mm and 30mm, for the width and height respectively and Choose 3 Side
5.	Click again to place the polygon.
6.	Click Finish Sketch after completing.

## STEP-12: Extrude PENTAGON
1.	Select Extrude.
2.	Select the PENTAGON sketch.
3.	Click again to place the value.
4.	Type in the value of 10mm. 
5.	Press ENTER to accept the value.

## STEP-13: Create a CIRCLE 
1.	Select Sketch > CIRCLE > CENTER CIRCLE.
2.	Now hover over the origin (Pentagan end side) of the sketch. You should see the cursor snap to this location.
3.	Click once to begin placing the CIRCLE.
4.	Type the Tab button and enter the value DIA 30mm and 20mm, inner and outer diameter respectively .
5.	Click again to place the circle.
6.	Click Finish Sketch after completing.

## STEP-14:  Extrude CIRCLE 
1.	Select Extrude.
2.	Select the pentogan sketch.
3.	Click again to place the value.
4.	Type in the value of 10mm on both side. 
5.	Press ENTER to accept the value.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

Output:

## RESULT: 
Thus, the 3D model is created from given isometric drawing.
4. 2.5 Mbps or faster download; 500 Kbps or faster upload

## **PROCEDURE**

1. Open Autodesk Fusion 360 and create a new design. Select the Top view (XY Plane), then click **Create Sketch**.
2. Draw a horizontal reference line from the sketch centre and mark two points 56 mm apart. These points will locate the centres of the circular features at the ends of the base plate.
3. At each point, draw a Ø36 mm circle. Add a concentric Ø16 mm circle inside each one, then apply the required dimensions using **Sketch Dimension**.
4. Use the Line tool to connect the two Ø36 mm circles along their top and bottom edges. Apply Tangent constraints so the lines meet the circles smoothly.
5. Trim the unwanted circle and line segments inside the profile, leaving a closed, slot-shaped base outline with two Ø16 mm holes. Click **Finish Sketch**.

<img width="741" height="437" alt="image" src="https://github.com/user-attachments/assets/d1abde07-fa4b-46f2-8d1a-2886d4b968fd" />


6. Select the base profile and click **Extrude**. Set the extrusion distance to 8 mm to create the base plate.
7. Select the top face of the base plate and create a new sketch. Draw a 40 mm × 10 mm rectangle for the vertical block, positioning it 10 mm from the edge of the base.
8. Finish the sketch, then extrude the rectangle upward by 32 mm.

<img width="730" height="812" alt="image" src="https://github.com/user-attachments/assets/18435249-f2ef-4185-a1c8-f49d47275145" />


9. Start a sketch on the vertical block’s top face. Draw a Ø30 mm circle to its left, positioning the circle’s centre 32 mm from the rectangle. Use Sketch Dimension to specify the diameter and distance.
10. Draw lines between the circle and rectangle along the top and bottom. Add Tangent constraints where the lines meet the circle, then trim away the extra segments to close the profile. Finish the sketch and extrude the profile by 10 mm to create the horizontal arm and circular boss.
11. Create a sketch on the top face and draw a Ø20 mm circle concentric with the existing circle. Use Extrude with the Cut option to make a through hole.
12. Start a sketch on the side face of the vertical block. Draw a right-angled triangle between the base plate and the block to define the supporting rib. Set the rib thickness to 12 mm, then extrude the profile to form the rib.
13. Verify the Ø16 mm and Ø20 mm holes, the 8 mm base thickness, the 32 mm block height, and the rib position. Save the finished model using the required file name.
14. Open the Drawing workspace and create an ISO-standard drawing. Add Front, Top, Side, and Isometric views, apply the required dimensions, review the views, and save the drawing.

## **INPUT**

<img width="626" height="520" alt="image" src="https://github.com/user-attachments/assets/50941c28-c1e1-4a12-a0b7-be0e6f0f6b25" />


## **OUTPUT**

<img width="727" height="645" alt="image" src="https://github.com/user-attachments/assets/6711b14f-94cf-4f63-a525-1b092aa76412" />

<img width="752" height="542" alt="image" src="https://github.com/user-attachments/assets/5dc50be5-86bf-48ce-ba40-b6bb655db5d6" />



## **RESULT**

Thus, the 3D model is created from the given isometric drawing.

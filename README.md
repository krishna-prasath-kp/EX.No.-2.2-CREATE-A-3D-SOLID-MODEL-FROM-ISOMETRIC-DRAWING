@@ -1,112 +1,54 @@
# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Register Number : 26017238
## Name : Krishna Prasath P
## Department : Information Technology


## **AIM**

To create a 3D model from given orthographic projection.

## REQUIREMENTS:

1. Autodesk Fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## **PROCEDURE**

1. Open Autodesk Fusion 360 and create a new design. Select the Top view (XY Plane), then click **Create Sketch**.
2. Draw a horizontal reference line from the sketch centre and mark two points 56 mm apart. These points will locate the centres of the circular features at the ends of the base plate.
3. At each point, draw a Ø36 mm circle. Add a concentric Ø16 mm circle inside each one, then apply the required dimensions using **Sketch Dimension**.
4. Use the Line tool to connect the two Ø36 mm circles along their top and bottom edges. Apply Tangent constraints so the lines meet the circles smoothly.

<img width="742" height="591" alt="image" src="https://github.com/user-attachments/assets/6818ffe0-e020-4030-ae7f-1a56da87908d" />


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

# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date : 12/10/2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE: 

Step 1: Sketch the base plate: Open Autodesk Fusion and start a new design. Click Create Sketch and select the XY (top) plane. Draw two circles of Ø36 mm with their centres on the horizontal axis, one on each side of the origin. Draw a concentric Ø16 mm circle inside each Ø36 mm circle for the holes. Draw two tangent lines joining the top and bottom of the outer circles, then trim the inner arcs to form the slot shape. Apply tangent and symmetry constraints, then click Finish Sketch.

Step 2: Extrude the base plate: Select the outer profile (leaving the two holes unselected) and use the Extrude command. Enter the thickness as 9 mm and choose New Body.Click OK. The slotted plate with two holes is created. Start a new sketch on the top face of the plate and draw a rectangle using the 2-Point Rectangle tool for the vertical block

Step 3: Extrude the vertical block and sketch the lug: Extrude the rectangle upward to form the vertical block and choose Join. Create a sketch on the front face of the block. Draw the tapered lug outline with angled lines meeting a rounded end, and add a circle at the centre of the rounded end for the hole.

Step 4: Extrude the lug: Finish the sketch and click Extrude. Select the lug profile and enter -10 mm as the distance. Choose Join so the lug merges with the block. The hole is cut through the lug.

Step 5: Sketch the boss circle Create a sketch on the top face of the lug. Draw a circle concentric with the hole, slightly larger than the lug end, to form the ring around the hole. Finish the sketch.

Step 6: Extrude the boss Use Extrude on the ring profile and give it the required height. Choose Join. The raised cylindrical boss with the through hole is formed.

Step 7: Draw the line for the rib Create a sketch on the side face of the block (or a mid-plane). Draw a line from the top of the block down to the edge of the base plate. This defines the slope of the triangular rib.

Step 8: Create the triangular rib (final model) Complete the right triangle profile for the rib and finish the sketch. Click Extrude, enter a small thickness, and choose Join. The final component is obtained: slotted base plate with two holes, vertical block, tapered lug with

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

Output:
<img width="1062" height="750" alt="Screenshot 2026-12-11 134853" src="https://github.com/user-attachments/assets/28a585f8-a29e-4f58-b266-7d093bc57fc5" />

## RESULT: 
Thus, the 3D model is created from given isometric drawing.



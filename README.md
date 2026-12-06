# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date :06-12-2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 


## PROCEDURE:

1. Create the Bottom Base Plate
Start by building the horizontal foundation that sits at the bottom of the part.

Select the Top Plane: Open a new sketch on the horizontal reference plane.

Sketch two circles on either end with a radius of 18 mm (diameter 36 mm). Space their centers 56 mm apart along a horizontal centerline.

<img width="547" height="495" alt="Screenshot 2026-11-30 183521" src="https://github.com/user-attachments/assets/a27527a6-3674-44e0-ac7b-ba005f1a4396" />

Draw two straight horizontal lines tangent to the top and bottom edges of both circles to form a closed shape.

Inside each of the two end circles, draw a concentric hole with a diameter of 16 mm.

Trim away the inner arcs of the outer circles so you have one clean outer boundary and two inner holes. Extrude this profile upward by a thickness of 8 mm.

2. Build the Vertical Upright Wall

Start a new sketch directly on the flat upper surface of the 8 mm base plate.

Sketch a rectangle centered between the two mounting holes. Make its length 40 mm and its thickness 10 mm. Ensure it aligns cleanly with the back edge of the base plate.

<img width="512" height="615" alt="Screenshot 2026-12-06 140809" src="https://github.com/user-attachments/assets/60f8623d-d267-4cd8-bb62-a852f9e12e4f" />

Extrude this rectangular profile upward by 32 mm (measuring from the top surface of the base plate).

3. Add the Upper Horizontal Arm and Cylindrical Boss
Now, extend the top arm outward from the vertical wall and form the hollow cylinder at its end.

Open a new sketch on the very top flat surface of the 32 mm tall vertical wall.

Draw a rectangle extending horizontally away from the front face of the vertical wall. The distance from the back of the vertical wall to the center of the cylinder at the end of this arm is 32 mm, and the arm's width matches the 40 mm width.The rectangular neck extends out with a thickness of 10 mm vertically.

Select the Front/Side Vertical Plane or the Top Face of the vertical wall. On the top face of the vertical wall, sketch the circular boss at a distance of 32 mm from the back edge, centered along the 40 mm width.

Draw the outer circle of the cylinder with a diameter of 30 mm and the inner through-hole with a diameter of 20 mm.

Connect this outer 30 mm circle back to the 40 mm wide vertical wall using straight tangent lines.The 10 mm thick vertical web extends forward by 32 mm from the vertical wall, and the 30 mm diameter cylinder sits right on top of that 10 mm thick horizontal plate.

5.Extrude the Top Plate and Boss:

First, sketch the 10 mm thick horizontal plate profile on the side or top and extrude it so it extends 32 mm out from the vertical wall, blending into the 30 mm outer circle at the end.

Next, sketch the 30 mm outer diameter circle at that same center point (32 mm from the wall) and extrude it upward by 10 mm above the top surface of the arm (giving the cylinder a total height of 20 mm from its bottom flat face to its top).

Finally, select the top flat ring of the cylinder, sketch a concentric circle of 20 mm diameter, and make a Cut-Extrude all the way through the cylinder and the plate beneath it.

6. Create the Triangular Support Rib
Finish the part by adding the angled reinforcement rib that connects the vertical wall to the bottom base plate.

Open a sketch on the mid-plane that slices right through the middle of the vertical wall and the base plate.

Using the line tool, sketch a right-angled triangle in the corner between the front face of the vertical wall and the top face of the base plate:

Start at the top front edge of the vertical wall.

Draw a vertical line straight down to the top surface of the base plate (32 mm).

Draw a horizontal line forward along the top of the base plate, stopping 10 mm before the front edge of the base plate.

Connect those two endpoints with a diagonal line to close the triangle.

Extrude this triangular sketch symmetrically (mid-plane) to a total thickness of 12 mm.

<img width="836" height="667" alt="Screenshot 2026-12-06 143957" src="https://github.com/user-attachments/assets/e3830898-bbb8-44ec-8049-adce13604c45" />


## INPUT:
<img width="1011" height="718" alt="Screenshot 2026-12-06 142527" src="https://github.com/user-attachments/assets/09060313-ccaa-418d-966c-8855ce362621" />


Output:
<img width="958" height="900" alt="Screenshot 2026-12-06 144145" src="https://github.com/user-attachments/assets/736d861b-18a9-462d-b0d1-6439d6f739d2" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.



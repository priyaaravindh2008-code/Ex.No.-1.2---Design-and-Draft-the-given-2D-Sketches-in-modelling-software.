# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE

Step 1: Set Up Reference Axes & Base Grid

1. Draw primary vertical and horizontal centerline axes intersecting at the origin (0, 0). 
2. Offset the main vertical centerline to the left and right by 50���� to establish parallel centerlines at �� =− 50 and �� =+ 50. 
3. Offset the main horizontal centerline up and down by 60���� to establish horizontal lines at �� =+ 60 and �� =− 60. 
4. Mark the 6 outer hole centers: 
Top-left: (− 50, 60) 
Top-right: (50, 60) 
Middle-left: (− 70, 0) (offset 20���� further left from �� =− 50) 
Middle-right: (70, 0) (offset 20���� further right from �� =+ 50) 
Bottom-left: (− 50, − 60) 
Bottom-right: (50, − 60) 


Step 2: Draw Central Geometry 

1. From center origin (0, 0):
* Draw the innermost circle with radius **��16**. 
* Draw concentric reference circles with radii **��21**,** ��32**, and **��40**. 
2. Construct the central web pattern: 
* Draw vertical parallel offset lines at �� =± 3 (total gap width 6����) through the center. 
* Construct 6 radial slots/spokes within the annular region between **��21** and **��32**.

<img width="662" height="547" alt="Screenshot 2026-12-01 174505" src="https://github.com/user-attachments/assets/e6dc9742-726e-4bcb-9f27-6b48ac2f763c" />


Step 3: Construct Outer Circular Features 

1. Hole Circles: 
Draw circles of radius **��15** at all 6 outer center points. 
2. Outer Bosses: 
* At top-left (− 50, 60), top-right (50, 60), bottom-left (− 50, − 60), and bottom-right (50, − 60), draw outer arcs of radius **��21**. 
* At middle-left (− 70, 0) and middle-right (70, 0), draw outer concentric circles of radius **��20**.


Step 4: Connect Tangent Lines & Fillets 

1. Outer Straight Tangents: 
Draw straight line segments tangent 
to the outer arcs connecting: 
* Top-left arc (��21) to middle-left arc (��20). * Bottom-left arc (��21) to middle-left arc (��20). * Top-right arc (��21) to middle-right arc (��20). * Bottom-right arc (��21) to middle-right arc (��20). 
2. Top & Bottom Inner Fillets: 
Create internal tangent fillets of radius **��20 ** connecting the top-left arc (��21) and top-right arc ( ��21), resting smoothly against the central **��40** boundary.
Create identical **��20** internal fillets at the bottom connecting the bottom-left arc (��21) and bottom-right arc (��21). 

<img width="647" height="597" alt="Screenshot 2026-12-01 174549" src="https://github.com/user-attachments/assets/2f32c623-104e-4bce-951e-017a69a8c59f" />

Step 5: Final Cleanup & Dimensioning 

1. Trim all overlapping construction geometry to leave a clean outer boundary and inner features. 
2. Apply centerlines, dimensions, hatch/shading, and radius annotations matching the technical drawing.

<img width="435" height="335" alt="Screenshot 2026-12-01 174638" src="https://github.com/user-attachments/assets/c4fc62ac-96d0-48d2-a78c-4e07d51f2e31" />


 
 ## OUTPUT

<img width="752" height="551" alt="Screenshot 2026-12-01 174700" src="https://github.com/user-attachments/assets/3cdaa99f-7a2f-448a-b691-9a2b2fdf9f84" />

 
<img width="992" height="697" alt="Screenshot 2026-12-01 175251" src="https://github.com/user-attachments/assets/d4684fce-46b2-4619-859a-bb5ca7998cab" />
 
 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.

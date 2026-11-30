# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Name : ARJUN M 
## Reg no. : 26017171
## Date :16/10/2026

## AIM: 

To create a 3D solid model of the given mechanical 
component/bracket using Autodesk Fusion 360, incorporating a 
two-distance chamfer on the vertical column as specified in the 
engineering design.   

## REQUIREMENTS:

CAD Software: Autodesk Fusion 360    
PNG 
Hardware: Personal Computer or Workstation with a standard 
mouse and internet connection 
Design Data: Dimensioned engineering drawing / sketch    
PNG

##PROCEDURE (AUTODESK FUSION 360) 


Step 1:  Modeling the Base Plate 

Open Autodesk Fusion 360 and create a new design. 
Click on Create Sketch and select the XY Plane (Top Plane). 
Use the Slot tool (or draw two circles of radius R18 connected by 
lines) to create the base plate profile with an overall length/width of 
56 mm.    
PNG 
Inside the circular ends, sketch two concentric circles, each with a 
diameter of  
ϕ16 mm.    
PNG 
Click Finish Sketch. 
Press E (Extrude), select the base profile (excluding the holes), and 
extrude it upwards by 8 mm to form the base plate.  


<img width="707" height="386" alt="image" src="https://github.com/user-attachments/assets/48327e32-e35d-451c-ad62-5eb3b2e5f05c" />

Step 2: Modeling the Vertical Column and Applying Chamfer (Two 

Distances Mode) 
Select the top face of the base plate and click Create Sketch. 
Draw a rectangle for the vertical column with a width of 40 mm 
positioned centrally, extending up to a height/depth reference of 32 
mm.    
PNG 
Click Finish Sketch. 
Press E (Extrude), select the rectangular profile, and extrude it 
upwards by 32 mm.    
PNG 
Apply Chamfer in Two Distances Mode: 
Go to the top toolbar and navigate to Modify > Chamfer. 
Click on the specific edge(s) of the vertical column where the 
chamfer needs to be applied. 
In the Chamfer dialog box, change the Type dropdown selection 
from Equal Distance to Two Distances. 
Enter the required Distance 1 and Distance 2 values according to 
your specification, and click OK.

<img width="678" height="336" alt="image" src="https://github.com/user-attachments/assets/794e9b8d-5333-4fa8-96cf-fb207a6293eb" />

Step 3: Modeling the Central Rib (Web) 

Construct a mid-plane (or select the YZ Plane passing through the 
center of the model) and create a sketch on it. 
Sketch a triangular rib profile connecting the base plate and the 
vertical column, matching the thickness reference of 12 mm.    
PNG 
Click Finish Sketch. 
Press E (Extrude), set the direction to Symmetric, and enter an 
overall thickness of 12 mm to create the supporting web.    
PNG

<img width="723" height="443" alt="image" src="https://github.com/user-attachments/assets/e7bcbe21-133a-4cb4-8c75-8d32411d697f" />

Step 4: Modeling the Horizontal Extension Arm 

Select the front vertical face of the column and click Create Sketch. 
Draw the extension arm profile with a width of 32 mm and a 
thickness of 10 mm, extending outward by 32 mm.    
PNG 
Click Finish Sketch. 
Press E (Extrude), select the profile, and extrude it to form the 
connecting arm.    
PNG 


Step 5: Modeling the Top Cylindrical Boss and Through-Hole 

Select the top face of the horizontal extension arm and click Create 
Sketch. 
Draw a circle with a diameter of  
ϕ30 mm.    
PNG 
Click Finish Sketch, press E (Extrude), and extrude it upwards by 
10 mm to form the cylindrical boss.    
PNG 
Select the top face of this newly created cylinder and click Create 
Sketch. 
Draw a concentric inner circle with a diameter of  
ϕ20 mm.    
PNG 
Click Finish Sketch, press E (Extrude), and drag the profile 
downward through the component to create the through-hole (Cut 
operation).    
PNG


<img width="712" height="325" alt="image" src="https://github.com/user-attachments/assets/866f7e14-006c-42c3-9382-af746736eb4f" />

Step 6: Review and Save 
Inspect the completed 3D model using the Orbit tool to ensure all 
dimensions, features, and the two-distance chamfer are accurately 
implemented.    
PNG 
Press Ctrl + S (or Cmd + S) to save your design to your Fusion 360 
project folder.

## output:


<img width="402" height="367" alt="image" src="https://github.com/user-attachments/assets/bc20da66-96b3-41ba-beda-67983ba37b88" />


<img width="712" height="512" alt="image" src="https://github.com/user-attachments/assets/94fcc3ea-e8eb-4c32-b187-6430240127a8" />

## RESULT: 

 Thus the given sketch is drawn and drafted using fusion 360


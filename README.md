# SESSION 8 – META (Camera Projection)

## Aim
To compute 2D image projection from 3D coordinates using the pinhole camera model.

## Dataset
ETH3D Camera Dataset
https://www.eth3d.net/datasets

## Objective
To apply projection formula and compute pixel coordinates for AR/VR systems.

## Formula
u = (f × X) / Z

## Input
f = 600
X = 3
Z = 6

## Procedure
Step 1: Define focal length
Step 2: Read X coordinate
Step 3: Read Z value
Step 4: Apply formula
Step 5: Compute u
Step 6: Display output

## Algorithm
Step 1: Start program
Step 2: Input f, X, Z
Step 3: Apply formula u = f * X / Z
Step 4: Compute result
Step 5: Display u
Step 6: Stop program

## Code Logic
u = f * X / Z

## Python Code
f = 600
X = 3
Z = 6
u = f * X / Z
print(u)

## Output
300 pixels

## Result
Projection coordinate calculated successfully.

## Industry Application
Used in Meta AR/VR systems for mapping 3D objects to 2D screens.

## Tools Used
Python
Google Colab
GitHub

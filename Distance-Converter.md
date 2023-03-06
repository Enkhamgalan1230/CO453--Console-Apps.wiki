# App01: Distance Converter
## Description
This application will allow users to convert measurement units to other units. There are 7 possible units to choose from and convert to. The user can input the value and see the output

### Features
1. Convert units to seven other units: miles, feet, metres, kilometres, centimetres, yards, and inches.
2. Prompt the user to select which unit to convert from.
3. Prompt the user to select which unit to convert to.
4. Output header messages.
5. Convert the distance entered into the to distance using the selected units.
6. Output the distance in the 'to' distance units.
7. Output an error message when an invalid distance is entered
8. Output an error message when an invalid unit choice is entered
9. Console interface. 
(All required features are available including one outstanding feature) 
## UML Design
### Activity Diagram
![Diagram](https://github.com/Enkhamgalan1230/CO453/blob/2ba8f5d084228f52e8c74269f0f1fc8cff7a1e8a/ConsoleAppProject/Images/Diagram.jpg)
### Class Diagram
![diag](https://github.com/Enkhamgalan1230/CO453/blob/7fbe3f6e5ae5e1d0e3b28cb1910f1581e7ab040a/ConsoleAppProject/Images/ClassDiagram1.png)

## Required Screen Shots
### Screen Shot 1 

![Screenshot1](https://github.com/Enkhamgalan1230/CO453/blob/71208e472c275c1d95c3d26b5960df76036148ab/ConsoleAppProject/Images/DistanceConv/Screenshot%201%20for%20dis.png)
<p> One Sample Conversion with valid data</p> 


### Screen Shot 2 
![Screenshot 2](https://github.com/Enkhamgalan1230/CO453/blob/71208e472c275c1d95c3d26b5960df76036148ab/ConsoleAppProject/Images/DistanceConv/Screenshot%202%20for%20dis.png)
<p> Entering an invalid distance. </p>

### Screen Shot 3
![Screenshot 3](https://github.com/Enkhamgalan1230/CO453/blob/71208e472c275c1d95c3d26b5960df76036148ab/ConsoleAppProject/Images/DistanceConv/Screenshot%203%20for%20dis%20.png)

<p>Entering an invalid choice of distance unit.</p>

### Screen Shot 4

![ss4 1](https://github.com/Enkhamgalan1230/CO453/blob/71208e472c275c1d95c3d26b5960df76036148ab/ConsoleAppProject/Images/DistanceConv/Screenshot%204%201%20for%20dis.png)

![ss4 2](https://github.com/Enkhamgalan1230/CO453/blob/71208e472c275c1d95c3d26b5960df76036148ab/ConsoleAppProject/Images/DistanceConv/Screenshot%204%202%20for%20dis.png)

![ss4 3](https://github.com/Enkhamgalan1230/CO453/blob/71208e472c275c1d95c3d26b5960df76036148ab/ConsoleAppProject/Images/DistanceConv/Screenshot%204%203%20for%20dis.png)

<p>Able to convert from 7 different units.</p>

## Feature Testing
### Unit Testing 
![UnitTest](https://github.com/Enkhamgalan1230/CO453/blob/71208e472c275c1d95c3d26b5960df76036148ab/ConsoleAppProject/Images/DistanceConv/Screenshot%205%20for%20dis.png)
![Manual test](https://github.com/Enkhamgalan1230/CO453/blob/17403d3c148a579dc049d8d9d2a7abc2648c1305/ConsoleAppProject/Images/IMG-1842.jpg)
<h3> Also I did manual checking on the paper one by one. </h3>

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2 | 10560 | 10560 | good |
| 02 | Feet to Miles | feet = 10560 | 2 | 2 | good |
| 03 | Miles to Metres | miles = 2 | 3218.688 | 3218.688 | good |
| 04 | Metres to Miles | metres = 3218.688 | 2 | 2 | good  |
| 05 | Metres to Feet | metres = 0.6096 | 2 | 2 | good |
| 06 | Feet to Metres | feet = 2 | 0.6096 | 0.6096 | good |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message & repeat | good  |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Error Message & repeat | good |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message & & repeat | good |

## Evaluation
1. Graphical User Interface 
2. Could have used more units 
3. Website access for users
4. Shorter code
5. Could have asked for restart from users after the application finished if necessary  
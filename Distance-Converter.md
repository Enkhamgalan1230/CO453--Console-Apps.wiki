# App01: Distance Converter
## Description
This application will allow users to convert measurement units to other units. There are 7 possible units to choose from and convert to. The user is able to input the value and see the output

### Features
1. Convert units to seven other units which are miles, feet, metres, kilometres, centimetres, yards, and inches.
2. Prompt the user to select which unit to convert from.
3. Prompt the user to select which unit to convert to.
4. Output header messages.
5. Convert the distance entered into the to distance using the selected units.
6. Output the distance in the to distance units.
7. Output an error message when an invalid distance is entered
8. Output an error message when an invalid unit choice is entered
9. Console interface. 

## UML Design
### Activity Diagram
*The student should replace this diagram with their own activity or use case diagram using a different colour other than blue.*
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*

## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01%203%20Conversion.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.
### Screen Shot 4
Screen shots showing that the outstanding features are working

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 |  | |
| 02 | Feet to Miles | feet = 10560 | 2.0 |  | |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 |  | |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 |  | |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 |  | |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 |  | |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat|  | |
| 02 | Invalid distance | miles = -50 | Error Message & repeat |  | |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat |  | |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation
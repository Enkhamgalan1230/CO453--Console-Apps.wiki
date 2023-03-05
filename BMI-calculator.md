# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Features
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
   Outputs the WHO (World Health Organisation) weight status.
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
![d](https://github.com/Enkhamgalan1230/CO453/blob/2c16ce48ed6aa68e50dc61b571fa66cc2e6009ee/ConsoleAppProject/Images/diagr.png)
### UML Class Diagram
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    
# Metric 
![bm1](https://github.com/Enkhamgalan1230/CO453/blob/e767e70d4272b09109f39d515a7d8f5e0eed2e57/ConsoleAppProject/Images/bmi/Screenshot%201%20bmi.png)
# Imperial
![bm2](https://github.com/Enkhamgalan1230/CO453/blob/e767e70d4272b09109f39d515a7d8f5e0eed2e57/ConsoleAppProject/Images/bmi/Screenshot%202%20bmi.png)
# Errors
![bm3](https://github.com/Enkhamgalan1230/CO453/blob/e767e70d4272b09109f39d515a7d8f5e0eed2e57/ConsoleAppProject/Images/bmi/Screenshot%203%20error.png)
![bm4](https://github.com/Enkhamgalan1230/CO453/blob/e767e70d4272b09109f39d515a7d8f5e0eed2e57/ConsoleAppProject/Images/bmi/Screenshot%204%20error.png)

### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |  |  |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Website
2. GUI
3. More options for gender and age
4. Less code
5. thanks.
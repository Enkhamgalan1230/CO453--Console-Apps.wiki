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
![diag](https://github.com/Enkhamgalan1230/CO453/blob/7fbe3f6e5ae5e1d0e3b28cb1910f1581e7ab040a/ConsoleAppProject/Images/ClassDiagram2.png)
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
| 01 | Underweight min | height = 1.625, weight = 45.5 | BMI = 17 |BMI =  17.2307  | good |
| 02 | Underweight max | height = 1.625, weight = 47.1 | BMI = 18 |BMI =  17.8366  | good |
| 03 | Healthy min | height = 1.625, weight = 50.0 | BMI = 18 |BMI =  18.9349  | good |
| 04 | Healthy max | height = 1.625, weight = 63.6 | BMI = 24 |BMI =  24.0852  | good |
| 05 | Overweight min | height = 1.625, weight = 65.9 | BMI = 25 |BMI =  24.9562  | good |
| 06 | Overweight max | height = 1.625, weight = 77.3 | BMI = 29 |BMI =  29.2733  | good |
| 07 | Obese min | height = 1.625, weight = 79.5 | BMI = 30 |BMI =  30.1065  | good |
| 08 | Obese max | height = 1.625, weight = 97.7 | BMI = 37 |BMI =  36.9988  | good|
| 09 | Underweight min | height = 1.727, weight = 45.5 | BMI = 15 |BMI =  15.2555  | good |
| 10 | Underweight max | height = 1.727, weight = 54.5 | BMI = 18 |BMI =  18.2730  | good |
| 11 | Underweight max | height = 1.727, weight = 56.8 | BMI = 19 |BMI =  19.0442  | good |
| 12 | Healthy min | height = 1.727, weight = 72.7 | BMI = 24 |BMI =  24.3752  | good |
| 12 | Healthy max | height = 1.727, weight = 75.0 | BMI = 25 |BMI =  25.1464  | good |
| 13 | Overweight min | height = 1.727, weight = 88.6 | BMI = 29 |BMI =  29.7063  | good |
| 14 | Overweight max | height = 1.727, weight = 90.9 | BMI = 30 |BMI =  30.4774  | good |
| 15 | Obese min | height = 1.727, weight = 97.7 | BMI = 32 |BMI =  32.7574  | good |
| 16 | Underweight min | height = 1.803, weight = 45.5 | BMI = 14 |BMI =  13.9965  | good |
| 17 | Underweight max | height = 1.803, weight = 59.1 | BMI = 18 |BMI =  18.1800  | good |
| 18 | Healthy min | height = 1.803, weight = 61.4 | BMI = 18 |BMI =  18.8876  | good |
| 19 | Healthy max | height = 1.803, weight = 79.5 | BMI = 24 |BMI =  24.4554  | good |
| 20 | Overweight min | height = 1.803, weight = 95.5 | BMI = 29 |BMI =  29.3773  | good |
| 21 | Extremely obese min | height = 1.524, weight = 93.2 | BMI = 40 |BMI =  40.1278  | good |
| 22 | Extremely obese max | height = 1.524, weight = 97.7 | BMI = 42 |BMI =  42.0653  | good |
| 23 | Extremely obese min | height = 1.549, weight = 97.7 | BMI = 40 |BMI =  40.71849  | good |
| 24 | Underweight min | height = 1.524, weight = 45.5 | BMI = 19 |BMI =  19.5903  | good |

*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Website
2. GUI
3. More options for gender and age
4. Less code
5. Could have asked for restart from users after the conversion 
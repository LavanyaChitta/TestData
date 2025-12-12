---
agent : agent
tools:
  - search/codebase
  - edit/editFiles
  - search
description: Generate Test data in CSV file based on the given specifications
---
 
create the test data directly in the CSV file and generate the data according to the specifications and save it to test_data.csv
 
Do not create a Node.js script or any type of script to generate this data
 
I want to only generate test data and updated it in the CSV file.

 
Please generate a CSV file containing records with the following fields and specifications:
 
I need to generate test data records. How many records would you like me to generate in the CSV file? ask this question first.
 
(Default: 10 records if not specified)
 
Generate [NUMBER] records in total, where [NUMBER] is the value you specify when running the prompt.
 
If no number is specified, default to 10 records.
 
Add data in small batches. Calculate the maximum batch size based on:
- Character length per record from the template
- Token limit constraints (typically 4000-8000 tokens per batch)
- Ensure batch size stays within safe limits to avoid truncation
Continue adding batches until the total count is reached.
 
Note: Don't ask me permission to click continue and generate the data directly in the CSV file. Whenever I feel it is enough I will stop the generation of data by myself.


-Need to create test data in .csv file based on the below template
-Template Path : Template.md
-Number of Records :
-Output File Name : TestData.csv
-Output File Path : TestData/TestData.csv
-Data Types : Mix of Random and Static values as per the template
-Static Values should be same for all records
-Random Values should be different for each record
-If any field is optional we can leave it blank
-If any field has dropdown options we need to select any one option randomly for each record
-If any field has specific range we need to follow that range while generating random values
-If any field has dependency on other field we need to follow that dependency while generating random values
-Fields with * are mandatory and should not be left blank
-Ensure the generated .csv file adheres to proper formatting and can be opened in spreadsheet software without issues
-Don't create python generate_test_data.py file just generate the TestData.csv file with records based on above instructions and template
-Deductibles and Water Damage Deductibles should only be populated if their corresponding Limit exists. If there is no Limit value, the Deductible must be blank.
- If Limit Contents header row values are available Then Limit - Equipment, Limit - Stock , Limit - Time element loss columns should be in .csv and rows values should be blank 

- If Deductible Contents header row values are available Then Deductible - Equipment, Deductible - Stock, Deductible - Tenant's Improvements columns should be in .csv and rows values should be blank 



-For each of the records, randomly decide if that record will use: 

Option A (Limit/Deductible Contents path): Fill "Limit Contents" and "Deductible Contents" columns, leave "Limit - Equipment/Stock/Time Element Loss" columns blank 

Option B (Limit - Equipment/Stock/Time Element Loss path): Leave "Limit Contents" and "Deductible Contents" blank, fill "Limit - Equipment/Stock/Time Element Loss" columns 


-For records choosing Option A (Limit Contents filled): 
Limit Contents: Random value between 10000-250000 
Deductible Contents: Random value between 500-2500 AND less than Limit Contents 
Water Deductible - Equipment, Water Deductible - Stock, Water Deductible - Tenant's Improvements: ALL BLANK 
Limit - Equipment, Stock, Limit - Time element loss: ALL BLANK 
Deductible - Equipment, Deductible - Stock, Deductible - Tenant's Improvement Element Loss: ALL BLANK 


-For records choosing Option B (Limit - Equipment/Stock/Time element loss filled): 
Limit Contents: BLANK 
Deductible Contents: BLANK 
Limit - Equipment: Random value >10000 
Deductible - Equipment: Random value >500 and < Limit - Equipment 
Water Deductible - Equipment: BLANK 
Limit - Stock: Random value >10000 
Deductible - Stock: Random value >500 and < 10000 
Water Damage Deductible - Stock: BLANK 
Limit - Time element loss: Random value >10000 
Deductible - Tenant's Improvements: Random value >500 and < Limit - Time element loss 
Water Deductible - Tenant's Improvements: BLANK 
-Records with both blank (no Limit Contents and no Limit – Equipment/equipment/Stock/Time element loss): 

All Limit, Deductible, and Water Deductible columns: BLANK 

Take postal code reference from C:\Users\LAVANYA.CHITTAJALLU\git_Copilot_Project\TestDataGeneration\Postalcodes.md 

 

Here is a sample record based on the provided template: 


Action*: Add (static)
Location ID : (Leave it as blank)
Location Code : (Leave it as blank)
Location Name : (Leave it as blank)
Country : Canada   
Address Line 1* : 16800 Ch Charles (Real Canada address) 
Address Line 2 : Some record leave it as blank 
Address Line 3 : Some record leave it as blank   
City* :  (Any Canada City name), take reference from path C:\Users\LAVANYA.CHITTAJALLU\git_Copilot_Project\TestDataGeneration\Postalcodes.md
County : (Leave it as blank)
State*(for US and CAN) :  (Real Canada Province), take reference from path C:\Users\LAVANYA.CHITTAJALLU\git_Copilot_Project\TestDataGeneration\Postalcodes.md  
Postal Code* : Take reference from path C:\Users\LAVANYA.CHITTAJALLU\git_Copilot_Project\TestDataGeneration\Postalcodes.md 
Latitude : 43.65107 ( >25.00 to <78.88 )
Longitude : -79.347015 ( >25.00 to < 78.88 )
NAICS Code* : 111160  
Percentage Split* : 100 (static)
Year Built* : 1995 (Select random value beteen 1980 to Present) 
Total Floor Area Sqft* : 1500 (Select random value >0) 
Number of Storeys* : 10 (Select random value <100) 
Constructive Class* : Modified Fire Resistive 
Sprinkler Protection* : (Full/half) 
Exterior Wall Type : Central 
Roof Construction : Central Alarm 
Fire Alarm* : Central
Security* : Central Alarm 
If contents is given below Building, Equipment, Stock, Tenant’s Improvements cannot be added Yellow rows added Green cannot be added 

Building Limit : 500000 and <99999999
Building Deductible : 1000 and < Building Limit
Water Damage Deductible: Optional
Equipment Limit : 500000 and <99999999
Equipment Deductible : 1000 and < Equipment Limit
Water Damage Deductible: Optional


Limit Contents : Randomly select the values (for few row >10000 to <250000 and few row leave it as blank) 
Deductible Contents : Randomly select the values (for few row >500 to <2500 and If Limit Contents is blank then leave it as blank and If Limit Contents is given then Deductible Contents should be less than Limit Contents)   
Water Damage Deductible Contents :  (Leave it as blank)
Ordinary Payroll Limit - Time element Loss : 
Group* : Cover Options- Default Cover (static)
Interior or Exterior EIFS panels or Polystyrene / Polyurethane Sandwich / Foam Panels has dropdowns as (Yes,No,Unknown) – can choose any one the above dropdown options randomly for each record   
Limit Time : 200000 (>200000 to <5000000>)
Deductible Dollars Time :  
Deductible Days Time : 50 (static <100)
Accumulation score has two options - Below observation point (static)
Year Upgrade : 2000 (random between Year Built to Present)
Risk Quality Score : 2 (between 0 to 10)
Risk Score : 2 (between 0 to 10)
Overridden Score : (Leave it as blank)
Property of Every Description : No 
Deductible POED : (Leave it as blank)
Water Damage Deductible POED : (Leave it as blank)
Limit - Equipment : >10000 (>10000 to <250000)
Deductible - Equipment : >500 and < Limit - Equipment 
Water Deductible - Equipment : (Leave it as blank)
Limit - Stock: >10000 
Deductible - Stock :>500 and <  Limit - Stock value
Water Damage Deductible -Stock : (Leave it as blank)
Limit - Time element loss : >10000 (>10000 to <250000)
Deductible - Tenant's Improvements : >500 and < Limit - Time element loss 
Water Deductible - Tenant's Improvements : (Leave it as blank)  
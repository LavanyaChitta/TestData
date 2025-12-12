-Need to create test data in .csv file based on the below template
-Template Path : Template.md
-Number of Records : 40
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
-Don't create python generate_test_data.py file just generate the TestData.csv file with 20 records based on above instructions and template
- If Limit Contents header row values are available Then Limit - E, Limit - s, Limit - T columns should be in .csv and rows values should be blank
- If Deductible Contents header row values are available Then Deductible - E, Deductible - S, Deductible - T columns should be in .csv and rows values should be blank
- If Water Damage Deductible Contents Then Water Deductible - E, Water Deductible - S, Water Deductible - T columns should be in .csv and rows values should be blank


-For each of the records, randomly decide if that record will use:
Option A (Limit/Deductible Contents path): Fill "Limit Contents" and "Deductible Contents" columns, leave "Limit - E/S/T" columns blank
Option B (Limit - E/S/T path): Leave "Limit Contents" and "Deductible Contents" blank, fill "Limit - E/S/T" columns

-For records choosing Option A (Limit Contents filled):
Limit Contents: Random value between 10000-250000
Deductible Contents: Random value between 500-2500 AND less than Limit Contents
Water Deductible - E, Water Deductible - S, Water Deductible - T: ALL BLANK
Limit - E, Limit - S, Limit - T: ALL BLANK
Deductible - E, Deductible - S, Deductible - T: ALL BLANK

-For records choosing Option B (Limit - E/S/T filled):
Limit Contents: BLANK
Deductible Contents: BLANK
Limit - E: Random value >10000
Deductible - E: Random value >500 and < Limit - E
Water Deductible - E: BLANK
Limit - S: Random value >10000
Deductible - S: Random value >500 and < Limit - S
Water Deductible - S: BLANK
Limit - T: Random value >10000
Deductible - T: Random value >500 and < Limit - T
Water Deductible - T: BLANK

-Records with both blank (no Limit Contents and no Limit - E/S/T):
All Limit, Deductible, and Water Deductible columns: BLANK




Here is a sample record based on the provided template:

Action*: Add
ID : 
Code :  
Name : 
Country : Canada  
Address Line 1* : 16800 Ch Charles (Real Canada address)
Address Line 2 : Some record leave it as blank
Address Line 3 : Some record leave it as blank  
City* : Toronto (Any Canada City name)
County :
State*(for US and CAN) : Ontario (Real Canada Province)  
Postal Code* : M5J 2N8 (Use postal code which is related to Province)
Latitude : 43.65107 ( >25.00 to <78.88 )
Longitude : -79.347015 ( >25.00 to < 78.88 )
Code* : 111160 
Split* : 100  
Year Built* : 1995 (Select random value beteen 1980 to Present)
Total Floor Area Sqft* : 1500 (Select random value >0)
Number of Storeys* : 10 (Select random value <100)
C Class* : Modified Fire Resistive
SbProtection* : (Full/half)
Exterior Wall Type : Central
Roof Construction : Central Alarm
Fire Alarm* : Central
Security* : Central Alarm
Limit Contents : Randomly select the values (for few row >10000 to <250000 and few row leave it as blank)
Deductible Contents : Randomly select the values (for few row >500 to <2500 and If Limit Contents is blank then leave it as blank and If Limit Contents is given then Deductible Contents should be less than Limit Contents)  
Water Damage Deductible Contents : Optional
Ordinary Payroll Limit - Time Element Loss :
Group* : Cover Options- Default Cover
I* : Yes  
Limit Time : 200000
Deductible Dollars Time : 
Deductible Days Time : 50
Accumulation score has two options - Below observation point
Year Upgrade : 2000
Risk Quality Score :
Score :
Overridden Score :
Property of Every Description : No
Deductible POED :
Water Damage Deductible POED :
Limit - E : >10000
Deductible - E : >500 and < Limit - E
Water Deductible - E : Optional
Limit - s : >10000
Deductible - S :>500 and < Limit - S
Water Deductible -S : Optional
Limit - T : >10000
Deductible - T : >500 and < Limit - T
Water Deductible - T : Optional

Remove Rows with Missing Prices
HANDLIN MISSSING VALUE
Select your data.
Go to Data → Filter.
Filter the Price column for (Blanks).
using IF Condiction find average of price
=IF(ISBLANK(E2),AVERAGE(E2:E35),E2)
for most datasets, filling missing prices with the median is preferred because it is less affected by extreme values.
Fill with "Unknown"
Create a new category called "MISSING"
=IF(ISBLANK(G2),"MISSING",G2)
Useful when the missing category itself may carry information.
CORRECT INCONSISTENT DATA
product name some column is staring lettre so we 
right click column replace "captialized  Each word"
Right click  replace value 
FIND TO "Electroncsc" , 
REPLACE VALUE:"Electronic
product  column right  click text proper
To clean the dataset, inconsistent values in the Product Name column were corrected by standardizing spelling and formatting. Typos in the Category column were identified and replaced with the correct category names (e.g., "Electroncs" → "Electronics)
REMOOVING DUPLICATE
Select your data table in Excel.
Go to Data → From Table/Range to open Power Query Editor.
Select the column(s) you want to check for duplicates
Click Remove Rows → Remove Duplicates.
SPLIT AND MEARGE
split Column by positin 
 Transform
 Select :custom no 6
  select Left most delimeted click ok
 MEARGE
 click "ADD" Click "custom column"
TYPE Brand Product 
TYPE[Brand Name]&" "&Product Name clck ok
Brand product  column will be Mearge
NUMBER FORMATTING
Select format data click 'E' column  change "Price"  into "CURRENCEY" 
=TEXT(BR_1[@MANFACTURE DATE],"DD-MM-YYYY
The manfacture date wil be display in'p column'
CONDITIONL FORMATING
Conditionl formatting 
click color scale conditionl using price column
 Using conditionl a formate using highlight cell BETEWEEN Accessories and Electronic
 with light RED FILL WITH DARK RED  Usng in the column 'G'


 
 
 


Power Query keeps the first occurrence and removes duplicate records.
Click Close & Load to load the cleaned data back into Excel.
Example

# Student Event Registration Formatter

## Description
This program formats student event registration details.

## Language Used
Python

## String Feature Used
strip(), title(), upper()

## Date/Time Feature Used
datetime

## Version History
- Version 1: Basic input and output
- Version 2: Added string formatting
- Version 3: Added date formatting

## Sample Output
Student Event Registration Summary
Name: Juan Dela Cruz
Name Code: JUAN DELA CRUZ
Section: MAGNESIUM
Event: Science Fair
Event Date: June 3, 2026
Language Used: Python
String Feature Used: strip(), title(), upper()
Date/Time Feature Used: datetime
Registration record created successfully.

## Reflection
In my first version, my program could collect the seven required student and event inputs and print a basic registration summary without cleaning extra spaces, fixing letter casing, or formatting the date into a readable string.
I improved my program by adding string formatting methods in Version2 and date formatting using the datetime module in Version 3.
The string method/function I used was strip(), title(), and upper() because strip() removes leading and trailing spaces, title() formats names and event titles cleanly, and upper()standardizes the name code and section in all capital letters.
The date/time feature I used was datetime (date and strftime) because it converts separate year, month, and day numbers into a clear, readable date like June 3, 2026.
The biggest change in my program was turning raw, unformatted user text and separate date numbers into a clean, consistent registration summary in Version 3.

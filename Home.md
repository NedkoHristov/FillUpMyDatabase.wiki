# Welcome to the FillUpMyDatabase wiki!

What we offer you is a simple product that will generate as much entries as you want.
And from entires we understand any type of it - CSV, SQL, plain text.

***

## For what you can use FillUpMyDatabase?
* Test of your import functionality;
* Performance testing;
* System testing (watching for timeouts, max upload file size, application specific restrictions, etc.);
* Easily finding bottlenecks (using large amount of data).


## How it works
User defines how much fields he wants and set specific field property:
Type;
Min/Max size (for suptable type);
Is the field auto-increment;
Separator (for text imports such as CSV)
Number of rows generated (If they are more than 500 user will get zip file);

## Output
### SQL file
Creating SQL file will allow user to specify does he want to update or insert new records:
* Insert statement;
* Delete + insert statement (handy if user wants to delete old import data and import new without updating);
* Update statement.
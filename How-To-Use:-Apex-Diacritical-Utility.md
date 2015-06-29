**Brief Description**

Developer's may not know if user input contains special characters or not. This could cause issues when comparing strings to stored data. This utility maps those special characters to their ASCII equivalent.

To see a full list of supported mappings, see Oracle's [Diacritical Character to ASCII Character Mapping](https://docs.oracle.com/cd/E29584_01/webhelp/mdex_basicDev/src/rbdv_chars_mapping.html) page. 

**Here's how to use this class**

Converting special characters

`String myConvertedString = DiacriticalUtility.toNonDiacritical(myStringToConvert);`

Finding special characters

`Boolean doesContainAccent = DiacriticalUtility.containsDiacritical(myString);`
#Input
##Input file
The program can read \*.csv files (comma separated values), with headers with a specific name (columns with other names will not be considered). The case (upper/lower) is not relevant. For a list of the abbreviations used see the Variable section. The values are checked for missing values and range validity. The values of the input variables wich are out of range are replaced with a missing value (not in the original file, only to perform the calculations).  

##Settings
You can change the settings according to your local situation. In the missing variables tab you can specify some parameters which can be used for the calculation as a replacement. The parameter can also be imported form a file (see Preferences).  

##Preferences
You can specify if the parameters and missing variables should be read from the command line, a parameter file (\*_PAR.txt) or both (file parameters have the precedence over command line parameters). The parameters in the \*_PAR.txt file should be specified as the following example:
```
Altitude 500
Latitude 46.0
FireSeasonStart 15.01
FireSeasonEnd 15.10
Climate 3  
```


#Output files
The program generates two files, one containing the results (xxx\_RESULTS.csv) and one reporting the log (xxx\_LOG.txt), which are stored in the same directory as the input file (xxx.csv). 
##_RESULTS.csv
Is a \*.csv file with the same format of the input file, but includes the columns of the new calculated variables.
##_LOG.txt  or _LOG.json
For each calculated variable, the calculation details are specified:
-   start: initial value
-   (required variables)->(used variables)
-   [parameters used]
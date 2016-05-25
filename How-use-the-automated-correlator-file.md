I've created a automated file for correlate columns of a CSV file. This file is ([./scripts/correlator.R](https://raw.githubusercontent.com/lpalomerol/Idibell.tools/master/scripts/correlator.R)) 

# Input parameters

This script receives two files:

* First parameter is dataset file, which must be a CSV separated by ";"  with columns header.
```csv
"","Cell.Line","EVI1_exp","EVI1.CP","SOX9_exp","Cosmic_ID","Cancer.Type","Rapamycin_IC_50","Rapamycin_AUC","Temsirolimus_IC_50","Temsirolimus_AUC"
"1","23132-87",109.3568,2,1058.954,910924,"digestive_system",NA,NA,-2.251668,0.787444
"2","5637",85.58164,3,478.508,687452,"urogenital_system",NA,NA,-0.470545,0.861901
"3","639-V",64.8821,3,20.7848,906798,"urogenital_system",NA,NA,-4.218998,0.780642
```

* Second parameter is rules file, which must be a CSV separated by ";" with following structure:

```csv
COLUMN1;COLUMN2;GROUP
EVI1_exp;Rapamycin_IC_50
EVI1_exp;Rapamycin_AUC
EVI1_exp;Temsirolimus_IC_50
```

* Third parameter is the output file where data would be stored.

# Output
Output format is `COLUMN1;COLUMN2;SUBGROUP;CORRELATION;P-VALUE`

```csv
COLUMN1;COLUMN2;SUBGROUP;CORRELATION;P-VALUE
EVI1_exp;Rapamycin_IC_50;NA;-0.0395618300561698;0.494111569312836
EVI1_exp;Rapamycin_AUC;NA;-0.0457310899304134;0.42922575368558
EVI1_exp;Temsirolimus_IC_50;NA;0.0620654490175279;0.129188565223579
EVI1_exp;Temsirolimus_AUC;NA;0.0646819321955281;0.113785231938787


```


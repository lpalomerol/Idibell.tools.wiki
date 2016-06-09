This script obtains cox models for RELAPSE and DEATH evnets at N groups of samples from a dataset vs the rest of them. 

## Input parameters:

* TCGA data: CSV file with death and relapse events, it must have this list of columns: Barcode, time.death, event.death, time.recur, event.recur


        "";"barcode";"last";"death";"recur";"bcr_followup_barcode";"time.death";"event.death";"time.recur";"event.recur"
        "1";"TCGA-A2-A04W";3102;NA;NA;"TCGA-A2-A04W";102;0;102;0
        "2";"TCGA-AN-A0AM";5;NA;NA;"TCGA-AN-A0AM";0;0;0;0
        "3";"TCGA-LL-A440";759;NA;NA;"TCGA-LL-A440";25;0;25;0

* List of files to compare, separated by semicolon. Those files should have one TCGA id by line
* Output folder data where the results would be stored

## Output parameters:

Generates a CSV with all analysis included. The defined columns are:

        NAME;EVENT;EVTS_SEL;EVTS_OTHER;COEF;HR;LOW.95;HIGH.95;P.WALD;P.LOG;PLOT.TERTILES
        analysys_name;relapse;6 of 57;75 of 669;-0.282785829800664;0.753681186625673;0.3274022145363;1.73497705835005;0.506214417887784;0.489008896347101;
        analysis_name;death;11 of 57;56 of 669;0.547100079411689;1.72823400264622;0.893873472219259;3.34140441654132;0.103856410779769;0.125197933929625;

## Sample usage

```Rscript ./batch_cox.R $FOLLOWUP_DATA_TCGA "$TMP_FOLDER/$FILE1_CLEAN;$TMP_FOLDER/$FILE2_CLEAN;$TMP_FOLDER/$FILE3_CLEAN;$TMP_FOLDER/$FILE4_CLEAN" $OUTPUT_FOLDER_TCGA```

## Useful info
This is a sample script which prepares the data and parses it prior executing this batch_cox.R

    #!/usr/bin/env bash

    function prepare {
      FILE=$1
      OUTPUT=$2
      echo "Rows before filtering $(wc -l $FILE)"
      sort $FILE | uniq  > $OUTPUT
      echo "Rows after removing duplicated $(wc -l $OUTPUT)"
    }

    function add_parsed_suffix {
     echo $(echo $1 | sed 's/tumors/tumors\.parsed/')
    }
    INPUT_FOLDER='../1.input'
    TMP_FOLDER='./tmp'
    OUTPUT_FOLDER='../3.output'
    SCRIPTS_PATH='c:/Users/lpalomero/Documents/GitHub/Idibell.tools/scripts/'
    mkdir -p $TMP_FOLDER

    echo "Lets prepare the input data, filtering duplicated values"

    FILE1='Neutral_missense_TCGA.txt'
    FILE1_CLEAN=$(add_parsed_suffix $FILE1)
    prepare $INPUT_FOLDER/$FILE1 $TMP_FOLDER/$FILE1_CLEAN

    echo "After filtering now the turn is do the cox models..."

    FOLLOWUP_DATA_TCGA='../../../../../../2.Data/TCGA/Brca/brca_followup.txt'

    Rscript $SCRIPTS_PATH/batch_cox.R $FOLLOWUP_DATA_TCGA "$TMP_FOLDER/$FILE1_CLEAN" $OUTPUT_FOLDER

    echo "Cox models done!, check $OUTPUT_FOLDER"


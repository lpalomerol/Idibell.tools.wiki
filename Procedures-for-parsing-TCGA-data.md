This page defines the main which shoud be user to parse the data retrieved from TCGA servers, [which can be found, for example, at this link](https://tcga-data.nci.nih.gov/tcga/dataAccessMatrix.htm?mode=ApplyFilter&showMatrix=true&diseaseType=BRCA&tumorNormal=TN&tumorNormal=T&tumorNormal=NT)

# Parse and process biotab clinical data

This process receives the raw data files (clinical and follow up data) from the patients generating a txt file with basic clinical data, follow up data and calculated fields (event.death, event.recur, time.death, time.recur)

## Input files

* Biotab clinical data from patients
* Biotab following data from patients

## Output files
* File with all clinical + following data fields
* File with basic clinical + following data plus calculated fields

## Process

1. Create special folder (in this example with the name ANALYSIS) for scripts and data
1. Download TCGA data
1. Extract Clinical/Biotab/nationwidechildrens.org_clinical_patient_brca.txt file to ANALYSIS/data
1. Extract **all** followup files with follow up data (files with column _new_tumor_event_dx_days_to_) to ANALYSIS/data
1. Download last version of **clinical_data_dataframe_tools.R** and **follow_up_dataframe_tools.R** script, they include the useful functions.
1. Download and adapt **clinical_data_merger.R" script, this script loads and processes the clinical + following data, generating the two output files.
1. Enjoy the new files.

# Merge genomic expression files

TCGA genomic expression raw data is divided in multiple files (as many files as number of patients). The objective of this task is generate a file with a matrix where the rows are the genes and the columns the patients.

## Input files

* TCGA Expression-Genes raw data files

## Output file

* One Tab Separated File with all expresson data samples in matrix format with renamed columns.

## Process

This process consist in download the data and call a bash script which does all necessary tasks.

1. Copy the Gene Expression Data from .\Expression-Genes\XXXXXXX\Level_3 into other like 'ANALYSIS/data*
1. Execute expression_data_merger filter.sh script, it generates a file with all data merged with name "data_expression_genes_merged.txt" name. **Caution. This process could be slow whith large amount of samples** 

     ./expression_data_merger.sh ./ANALYSIS/data/US82800149_25197601* 

# Filter Expression-Genes matrix

Work with big gene expression files could be sometimes annoying, so one script was created in order to load only the necessary data to R scripts. This script is **tools/gene_expression_data_filter.sh** and filters all the genes except the selected subset

## Input files

 * Gene expression values matrix

## Output files

 * Gene expression values matrix only for subset of genes.

## Process

    sh ./tools/gene_expression_data_filter expression_data_matrix.txt GENES_TO_FILTER filtered_expression_data_matrix.txt

For example, if you want filter the genes ACTA1 and VIM, **GENES_TO_FILTER** should be defined as **ACTA1\\|VIM**, caution with the separator: backslash (\\) and pipe (|)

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
Work with big gene expression files could be sometimes annoying, so one script was created in order to load only the necessary data to R scripts. This script is **tools/gene_expression_data_filter.sh** and filters all the genes except the selected subset

## Input files

 * Gene expression values matrix

## Output files

 * Gene expression values matrix only for subset of genes.

## Process

    sh ./tools/gene_expression_data_filter expression_data_matrix.txt GENES_TO_FILTER filtered_expression_data_matrix.txt

For example, if you want filter the genes ACTA1 and VIM, **GENES_TO_FILTER** should be defined as **ACTA1\\|VIM**, caution with the separator: backslash (\\) and pipe (|)
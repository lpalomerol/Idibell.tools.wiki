The file ./scripts/merge_by_column.R (at https://github.com/lpalomerol/Idibell.tools/blob/master/scripts/merge_by_column.R) allows merge two csv files by one common column.

For using it (with cygwin):

` Rscript.exe merge_by_column.R -l PATH_TO_FILE_1 -r PATH_TO_FILE_2 -c "Column.Name" -o PATH_TO_OUTPUT_FILE -i`

Columns description: 


        -l CHARACTER, --left=CHARACTER
                First file to merge

        -r CHARACTER, --right=CHARACTER
                Second file to merge

        -o CHARACTER, --output=CHARACTER
                Output file

        -c CHARACTER, --column=CHARACTER
                Common column to merge

        -i, --ignore_case
                Merge columns ignoring casing

        -v, --verbose
                Make the process verbose (displaying process information)

        -h, --help
                Show this help message and exit

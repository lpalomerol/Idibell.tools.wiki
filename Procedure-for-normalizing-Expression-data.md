Normalizator.R script receives an expresssion matrix data and executes a defined normalization process.

    Usage: normalizator.R [options]


    Options:
        -i CHARACTER, --input=CHARACTER
                Input file

        -o CHARACTER, --output=CHARACTER
                Output file

        -m CHARACTER, --method=CHARACTER
                Normalization method [default= log2]

        -s CHARACTER, --separator=CHARACTER
                File separator (for input and output) [default=         ]

        -h, --help
                Show this help message and exit

There are, at the time of writing this wiki, 3 normalization processes: log, log2, log10
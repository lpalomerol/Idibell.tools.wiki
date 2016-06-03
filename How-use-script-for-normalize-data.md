The script called "normalizator.R" executes the normalization process for datasets, mainly expression datasets.

**Included Normalizations**

* log (natural log)
* log2 (base2 log)
* log10 (base10 log)

**How use this script**

``` Rscript normalizator.R -i fileToNormalize -o outputFile -m Normalization_method(see above) ```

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


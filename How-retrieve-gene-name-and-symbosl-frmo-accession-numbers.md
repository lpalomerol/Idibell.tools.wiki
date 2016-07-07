There is a script at ./scripts/translators/genbank_translator.R which receives a TSV file and generates a CSV with the annotated codes

    ./genbank_translator.R -f input.file.txt -o output.file.txt

#File formats

## Input file format
Tab separated file with at least one column "GB_ACC"

    ID      GB_ACC
    1       NM_000014
    2       NM_000015
    3       NM_000016
    4       NM_000017
    5       NM_000018
    6       NM_000019
    7       NM_000020
    8       NM_000021
    9       NM_000022



## Output file format
    
    GB_ACC  ID      ENTREZID        SYMBOL  GENENAME
    NM_000014       1       2       A2M     alpha-2-macroglobulin
    NM_000015       2       10      NAT2    N-acetyltransferase 2 (arylamine N-acetyltransferase)
    NM_000016       3       34      ACADM   acyl-CoA dehydrogenase, C-4 to C-12 straight chain
    NM_000017       4       35      ACADS   acyl-CoA dehydrogenase, C-2 to C-3 short chain
    NM_000018       5       37      ACADVL  acyl-CoA dehydrogenase, very long chain
    NM_000019       6       38      ACAT1   acetyl-CoA acetyltransferase 1
    NM_000020       7       94      ACVRL1  activin A receptor type II-like 1
    NM_000021       8       5663    PSEN1   presenilin 1
    NM_000022       9       100     ADA     adenosine deaminase

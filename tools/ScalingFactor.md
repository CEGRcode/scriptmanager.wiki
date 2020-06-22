The ScalingFactor tool is used to calculate a value for normalizing matrix data.


Usage: script-manager read-analysis scaling-factor [-t | -n | -b] [-hV]
       [-c=<controlBAM>] [-f=<blacklistFilter>] [-m=<minFrac>]
       [-o=<outputBasename>] [-w=<window>] <bamFile>

Description:

Calculate the factor as either total tag normalization or normalization of
ChIP-seq data with control (PMID:22883957)


  -o, --output=<outputBasename>
                    Specify output file
  -f, --blacklist=<blacklistFilter>
                    specify blacklist file to filter by
  -c, --control=<controlBAM>
                    control BAM file
  -w, --window-size=<window>
                    window size for NCIS-related scaling types (default=500)
  -m, --min-fraction=<minFrac>
                    minimum fraction for NCIS-related scaling types (default=0.
                      75)
  -h, --help        Show this help message and exit.
  -V, --version     Print version information and exit.


## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.


## General Options

| Option | Description |
| ------ | ----------- |
| -h, --help | Show this help message and exit. |
| -V, --version | Print version information and exit. |

## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<outputBasename> | specify output file for composite values |


## Scale Options

| Option | Description |
| ------ | ----------- |
| -t, --total-tag | total tag scaling (default) |
| -n, --ncis | ncis normalization with window size in bp and unitless minimum fraction (default-size=500, default-fraction=0.75) |
| -b, --both | ncis with total tag (default-size=500, default-fraction=0.75) |

[Liang & Keles (BMC Bioinf 2012)](https://pubmed.ncbi.nlm.nih.gov/22883957/)





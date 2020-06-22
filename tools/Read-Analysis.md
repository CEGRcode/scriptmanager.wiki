These Read Analysis tools are mostly tools that work with the [custom Matrix file formats]().

Most commonly used  is the TagPileup tool.

Others manipulate files to calculate normalization factors, normalize the data, or other manipulations and transformations of read info.



## General Options (common to all ScriptManager tools)

| Option | Description |
| ------ | ----------- |
| -h, --help | Show this help message and exit. |
| -V, --version | Print version information and exit. |


# aggregate-data

The AggregateData tool is used to process a bunch of matrix files into one matrix file.

Usage: script-manager read-analysis aggregate-data [--sum | --avg | --med |
       --mod | --min | --max | --var] [-fhmV] [-l=<startCOL>] [-o=<output>]
       [-r=<startROW>] [<inputFiles>...]

Description:

Compile data from tab-delimited file into matrix according to user-specified
metric

  -m, --merge             merge to one file




## Input Options

Since this tool process a bunch of files together, there are two ways of feeding input files:

(1) You can list them out in the command line tool,

`java -jar ScriptManager.jar read-analysis aggregate-data matFile1 matFile2 ... matFileX <OPTIONS>`

(2) or you can write all the paths for all your files in a single file and pass that as the input using the `-f` flag

`java -jar ScriptManager.jar read-analysis aggregate-data inputFile -f <OPTIONS>`

where inputFile is listed out line by line:

`/path/to/matFile1`
`/path/to/matFile2`
`...`
`/path/to/matFileX`

_Note that absolute file paths are easier to work with. For relative paths, you'll have to check that they are built with respect to the ScriptManager directory._




## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<output> | Specify output file, default is "aggregate_matrix.txt" or the input filename if -f flag used |

The file output can be specified by the user using this flag. Otherwise the output will be `aggregate_matrix.txt` in the same directory as ScriptManager. Or based on the input filename if the `-f` flag is used.


## Aggregation Method Options

| Option | Description |
| ------ | ----------- |
| --sum | use summation method (default) |
| --avg | use average method |
| --med | use median method |
| --mod | use mode method |
| --min | use minimum method |
| --max | use maximum method |
| --var | use positional variance method |



## Coord Start Options

| Option | Description |
| ------ | ----------- |
| -r, --start-row |  |
| -l, --start-col |  |





# scale-matrix

The ScaleMatrix tool...


Usage: script-manager read-analysis scale-matrix [-hV] [-l=<startCOL>]
       [-o=<output>] [-r=<startROW>] [-s=<scale>] <matrix>

Description:

Apply a user-specified scaling factor to tab-delimited matrix data

## Positional Input

This tool takes a single matrix file for input.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<output> | specify output filename |



## Scale Options

| Option | Description |
| ------ | ----------- |
| -s, --scaling-factor | scaling factor (default=1) |




## Coord Start Options

| Option | Description |
| ------ | ----------- |
| -r, --start-row |  |
| -l, --start-col |  |



# scaling-factor

The ScalingFactor tool is used to calculate a value for normalizing matrix data.


Usage: script-manager read-analysis scaling-factor [-t | -n | -b] [-hV]
       [-c=<controlBAM>] [-f=<blacklistFilter>] [-m=<minFrac>]
       [-o=<outputBasename>] [-w=<window>] <bamFile>

Description:

Calculate the factor as either total tag normalization or normalization of
ChIP-seq data with control (PMID:22883957)



  -f, --blacklist=<blacklistFilter>
                    specify blacklist file to filter by
  -c, --control=<controlBAM>
                    control BAM file
  -w, --window-size=<window>
                    window size for NCIS-related scaling types (default=500)
  -m, --min-fraction=<minFrac>
                    minimum fraction for NCIS-related scaling types (default=0.
                      75)



## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.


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








# similarity-matrix (suspended)

Usage: script-manager read-analysis similarity-matrix [-hV] [-o=<output>]
       <inputFile>

      <inputFile>
  -o, --output=<output>   Specify output file
  -h, --help              Show this help message and exit.
  -V, --version           Print version information and exit.














# tag-pileup


The TagPileup tool is used to look at read density across a bed file. This tool has perhaps the most complex option structure of the ScriptManager tools.


The help guide groups the options by their relation to different aspects of ScriptManager:





Usage: script-manager read-analysis tag-pileup [-1 | -2 | -a | -m] [--separate
       | --combined] [-N | -w | -W=<winVals> | -g | -G=<gaussVals> <gaussVals>
       [-G=<gaussVals> <gaussVals>]...] [-dhptVz] [--cdt] [--tab] [-M
       [=<outputMatrix>]]... [-b=<binSize>] [--cpu=<cpu>]
       [-f=<blacklistFilter>] [-n=<MIN_INSERT>] [-o=<outputComposite>]
       [-s=<shift>] [-x=<MAX_INSERT>] <bedFile> <bamFile>

Description:

Pileup 5' ends of aligned tags given BED and BAM files according to
user-defined parameters

## Positional Inputs

| Option | Description |
| ------ | ----------- |
| bedFile | The BED file with reference coordinates to pileup on. |
| bamFile | The BAM file from which we remove duplicates. Make sure its indexed! |

## General Options

| Option | Description |
| ------ | ----------- |
| -d, --dry-run | print all parameters without running anything |


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output-composite=<outputComposite> | specify output file for composite values |
| -M, --output-matrix[=<outputMatrix>] | specify output basename for matrix files (files each for sense and anti will be output) |
| -z, --gzip | output compressed output (default=false) |
| --cdt |  output matrix in cdt format (default) |
| --tab | output matrix in tab format |


## Read Options

| Option | Description |
| ------ | ----------- |
| -1, --read1 | pileup of read 1 (default) |
| -2, --read2 | pileup of read 2 |
| -a, --all-reads | pileup all reads |
| -m, --midpoint | pile midpoint (require PE) |


## Strand Options

| Option | Description |
| ------ | ----------- |
| --separate | select output strands as separate (default) |
| --combined | select output strands as combined |

## Composite Transformation/Smoothing Options

| Option | Description |
| ------ | ----------- |
| -N, --no-smooth | no smoothing applied to composite (default) |
| -w, --window-smooth | sliding window smoothing applied to composite using default 3 bins for window size |
| -W, --window-values=<winVals> | sliding window smoothing applied to composite with user specified window size (in #bins) |
| -g, --gauss-smooth | gauss smoothing applied to composite using default values: 5 bins and 3 standard deviations |
| -G, --gauss-values=<gaussVals> <gaussVals> | gauss smoothing applied to composite with user specified standard deviation(SD) size (in #bins) followed by the number of SD |

There are three available options for smoothing:
1. No smooth
2. Window smooth
3. Gaussian smooth

For the window smoothing, you can indicate a window size for applying the sliding window for smoothing with an integer. This integer indicates the number of bins per window (bins defined and explained in the "Calculation Options"). You can use the `-w` flag as a shortcut for the GUI version default value of 3.

For the gaussian smoothing, you can think of the stnadardeviaiton size as the

`<image-of-gaussian-equation>`


## Calculation Options

| Option | Description |
| ------ | ----------- |
| -s, --shift=<shift> | set a shift in bp (default=0bp) |
| -b, --bin-size=<binSize> | set a bin size for the output (default=1bp) |
| -t, --standard | set tags to be equal (default=false) |
| --cpu=<cpu> | set number of CPUs to use (default=1) |


## Filter Options

| Option | Description |
| ------ | ----------- |
| -f, --blacklist-filter=<blacklistFilter> | specify a blacklist file to filter BED by, must use with -t flag |
| -p, --require-pe | require proper paired ends (default=false), automatically turned on with any of flags -mnx |
| -n, --min-insert=<MIN_INSERT> | filter by minimum insert size in bp, require PE (default=no minimum) |
| -x, --max-insert=<MAX_INSERT> | filter by maximum insert size in bp, require PE (default=no maximum) |


# Composite Plot Figure

For visualizing composite data like the GUI window, you need to use a separate tool in the CLI tools. See [composite-plot](link-to-composite-fig-gen-tool)






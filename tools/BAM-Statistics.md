




# bam-correlation

Usage: script-manager bam-statistics bam-correlation [-1 | -2 | -a | -m] [-fhV]
       [-b=<binSize>] [--cpu=<cpu>] [-o=<outputBasename>] [-t=<tagshift>]
       [<inputFiles>...]

Description:

Genome-Genome correlations for replicate comparisons given multiple sorted and
indexed (BAI) BAM files.
      [<inputFiles>...]      The BAM file whose statistics we want.
  -f, --files                Input file list of BAM filepaths to correlate
                               (formatted so each path is on its own line)



## Input Options

Since this tool process a bunch of files together, there are two ways of feeding input files:

(1) You can list them out in the command line tool,

`java -jar ScriptManager.jar read-analysis bam-correlation bamFile1 bamFile2 ... bamFileX <OPTIONS>`

(2) or you can write all the paths for all your files in a single file and pass that as the input using the `-f` flag

`java -jar ScriptManager.jar read-analysis bam-correlation inputFile -f <OPTIONS>`

where inputFile is listed out line by line:

`/path/to/bamFile1`
`/path/to/bamFile2`
`...`
`/path/to/bamFileX`

_Note that absolute file paths are easier to work with. For relative paths, you'll have to check that they are built with respect to the ScriptManager directory._



## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<outputBasename> | Specify output file, default is "correlation_matrix" or the input filename if -f flag used |






                             
  -t, --tag-shift=<tagshift> tag shift in bp (default 0)
  -b, --bin-size=<binSize>   bin size in bp (default 10)
      --cpu=<cpu>            CPUs to use (default 1)



Select Read to output:
	(select no more than one of these options)
  -1, --read1                output read 1 (default)
  -2, --read2                output read 2
  -a, --all-reads            output combined
  -m, --midpoint             output midpoint (require PE)


# pe-stat


Usage: script-manager bam-statistics pe-stat [-dhsV] [-n=<MIN_INSERT>]
       [-o=<outputBasename>] [-x=<MAX_INSERT>] <bamFile>

Description:

Generates Insert-size Histogram statistic (GEO requirement) and outputs BAM
Header including alignment statistics and parameters given a sorted and indexed
(BAI) paired-end BAM File.


## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<outputBasename> | specify output basename, default is the BAM input filename without extension |
| -s, --summary | write summary of insert histogram by chromosome (default false) |
| -d, --duplication-stats | calculate duplication statistics if this flag is used (default false) |


## Filter Options

| Option | Description |
| ------ | ----------- |
| -n, --min=<MIN_INSERT> | histogram range minimum (0 default) |
| -x, --max=<MAX_INSERT> | histogram range maximum (1000 default) |




# se-stat

Usage: script-manager bam-statistics se-stat [-hV] [-o=<output>] <bamFile>

Description:

Output BAM Header including alignment statistics and parameters given any
indexed (BAI) BAM File.


## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.



## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<output> | Specify output file |


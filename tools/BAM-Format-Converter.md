<Description of BAM-Format-Converter tool>



## Filter Options


| Option | Description |
| ------ | ----------- |
| -p, --mate-pair | require proper mate pair (default not required) |
| -n, --min-insert=<MIN_INSERT> | filter by min insert size in bp |
| -x, --max-insert=<MAX_INSERT> | filter by max insert size in bp |



# bam-to-bed

Usage: script-manager bam-format-converter bam-to-bed [-1 | -2 | -a | -m | -f]
       [-hpsV] [-n=<MIN_INSERT>] [-o=<output>] [-x=<MAX_INSERT>] <bamFile>

Description:

Convert BAM file to BED file


## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.



## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<output> | specify output directory (name will be same as original with .bed ext) |
| -s, --stdout | stream output file to STDOUT (cannot be used with "-o" flag) |



# Read Options

| Option | Description |
| ------ | ----------- |
| -1, --read1 | output read 1 (default) |
| -2, --read2 | output read 2 |
| -a, --all-reads | output combined |
| -m, --midpoint | output midpoint (require PE) |
| -f, --fragment | output fragment (requires PE) |




# bam-to-bedgraph

Usage: script-manager bam-format-converter bam-to-bedgraph [-1 | -2 | -a | -m]
       [-hpV] [-n=<MIN_INSERT>] [-o=<outputBasename>] [-x=<MAX_INSERT>]
       <bamFile>

Description:

Convert BAM file to bedGraph file



## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<outputBasename> | specify output directory (name will be same as original with _<strand>.bedgraph ext) |
| -s, --stdout | stream output file to STDOUT (cannot be used with "-o" flag) |



# Read Options

| Option | Description |
| ------ | ----------- |
| -1, --read1 | output read 1 (default) |
| -2, --read2 | output read 2 |
| -a, --all-reads | output combined |
| -m, --midpoint | output midpoint (require PE) |





# bam-to-gff


Usage: script-manager bam-format-converter bam-to-gff [-1 | -2 | -a | -m | -f]
       [-hpsV] [-n=<MIN_INSERT>] [-o=<output>] [-x=<MAX_INSERT>] <bamFile>

Description:

Convert BAM file to GFF file



## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<output> | specify output directory (name will be same as original with .gff ext) |
| -s, --stdout | stream output file to STDOUT (cannot be used with "-o" flag) |



# Read Options

| Option | Description |
| ------ | ----------- |
| -1, --read1 | output read 1 (default) |
| -2, --read2 | output read 2 |
| -a, --all-reads | output combined |
| -m, --midpoint | output midpoint (require PE) |
| -f, --fragment | output fragment (requires PE) |






# bam-to-bed

Usage: script-manager bam-format-converter bam-to-scidx [-1 | -2 | -a | -m]
       [-hpsV] [-n=<MIN_INSERT>] [-o=<output>] [-x=<MAX_INSERT>] <bamFile>

Description:

Convert BAM file to scIDX file


## Positional Input

This tool takes a single BAM file for input. As with other tools, this tool requires the BAM file be indexed.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<output> | specify output directory (name will be same as original with .tab ext) |
| -s, --stdout | stream output file to STDOUT (cannot be used with "-o" flag) |



# Read Options

| Option | Description |
| ------ | ----------- |
| -1, --read1 | output read 1 (default) |
| -2, --read2 | output read 2 |
| -a, --all-reads | output combined |
| -m, --midpoint | output midpoint (require PE) |




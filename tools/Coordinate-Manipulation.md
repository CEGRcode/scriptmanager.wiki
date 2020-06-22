<Coordinate Manipulation tools description>



## General Options

| Option | Description |
| ------ | ----------- |
| -h, --help | Show this help message and exit. |
| -V, --version | Print version information and exit. |



# bed-to-gff

Usage: script-manager coordinate-manipulation bed-to-gff [-hsV] [-o=<output>]
       <bedFile>

Description:

Converts BED file format to GFF file format


## Positional Input

This tool takes a single [BED file]() for input.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output | specify output directory (default name will be same as original with .gff ext) |
| -s, --stdout | output gff to STDOUT |



# gff-to-bed


Usage: script-manager coordinate-manipulation gff-to-bed [-hsV] [-o=<output>]
       <gffFile>

Description:

Converts GFF file format to BED file format



## Positional Input

This tool takes a single [GFF file]() for input.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output | specify output directory (default name will be same as original with .bed ext) |
| -s, --stdout | output bed to STDOUT |




# expand-bed

Usage: script-manager coordinate-manipulation expand-bed [-hsV] [-b=<border>]
       [-c=<center>] [-o=<output>] <bedFile>

Description:

Expands input BED file by adding positions to the border or around the center


## Positional Input

This tool takes a single [BED file]() for input.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output | specify output directory (default name will be same as original with .gff ext) |
| -s, --stdout | output gff to STDOUT |



## Expansion Options

| Option | Description |
| ------ | ----------- |
| -c, --center | expand from center (default, at 250bp) |
| -b, --border | add to border |




# expand-gff


Usage: script-manager coordinate-manipulation expand-gff [-hsV] [-b=<border>]
       [-c=<center>] [-o=<output>] <gffFile>

Description:

Expands input GFF file by adding positions to the border or around the center




## Positional Input

This tool takes a single [GFF file]() for input.



## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output | specify output directory (default name will be same as original with .bed ext) |
| -s, --stdout | output bed to STDOUT |


## Expansion Options

| Option | Description |
| ------ | ----------- |
| -c, --center | expand from center (default, at 250bp) |
| -b, --border | add to border |








# sort-bed


Usage: script-manager coordinate-manipulation sort-bed [-hV] [-c=<center>]
       [-o=<outputBasename>] [-x=<index> <index>]... <bedFile> <cdtReference>

Description:

Sort a CDT file and its corresponding BED file by the total score in the CDT
file across the specified interval
      <bedFile>           the BED file to sort
      <cdtReference>      the reference CDT file to sort the input by
  -o, --output=<outputBasename>
                          specify output file basename (no .cdt/.gff extension,
                            script will add that)
  -c, --center=<center>   sort by center on the input size of expansion in bins
                            (default=100)
  -x, --index=<index> <index>
                          sort by index from the specified start to the
                            specified stop (0-indexed and half-open interval)








# sort-gff


Usage: script-manager coordinate-manipulation sort-gff [-hV] [-c=<center>]
       [-o=<outputBasename>] [-x=<index> <index>]... <gffFile> <cdtReference>
Sort a CDT file and its corresponding GFF file by the total score in the CDT
file across the specified interval
      <gffFile>           the GFF file to sort
      <cdtReference>      the reference CDT file to sort the input by
  -o, --output=<outputBasename>
                          specify output file basename (no .cdt/.gff extension,
                            script will add that)
  -c, --center=<center>   sort by center on the input size of expansion in bins
                            (default=100)
  -x, --index=<index> <index>
                          sort by index from the specified start to the
                            specified stop (0-indexed and half-open interval)









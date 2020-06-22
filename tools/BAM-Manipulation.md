

# bam-indexer

CommandLine tools already exist for this function. This tool only exists as a GUI wrapper in ScriptManager.

Please see the [Samtools index tool](http://www.htslib.org/doc/samtools-index.html) or the [Picard BuildBamIndex tool](https://broadinstitute.github.io/picard/command-line-overview.html#BuildBamIndex).



# remove-duplicates

CommandLine tools already exist for this function. This tool only exists as a GUI wrapper in ScriptManager.

Please see the [Samtools markdup tool](http://www.htslib.org/doc/samtools-markdup.html) or the [Picard MarkDuplicates tool](https://broadinstitute.github.io/picard/command-line-overview.html#MarkDuplicates).



# filter-pip-seq

Usage: script-manager bam-manipulation filter-pip-seq [-hV] [-f=<filterString>]
       [-o=<output>] <bamFile> <genomeFASTA>

Description:

Filter BAM file by -1 nucleotide. Requires genome FASTA file. Note this program
does not index the resulting BAM file and user must use appropriate samtools
command to generate BAI.


## Output Options

| Option | Description |
| ------ | ----------- |
| -o, --output=<output> | specify output file (default=<bamFileNoExt>_PSfilter.bam) |



  -f, --filter=<filterString>
                          filter by upstream sequence, works only for
                            single-nucleotide A,T,C, or G. (default seq ='T')





# merge-bam

CommandLine tools already exist for this function. This tool only exists as a GUI wrapper in ScriptManager.

Please see the [Samtools merge tool](http://www.htslib.org/doc/samtools-merge.html) or the [Picard MergeBamAlignment tool](https://broadinstitute.github.io/picard/command-line-overview.html#MergeBamAlignment).



# sort-bam

CommandLine tools already exist for this function. This tool only exists as a GUI wrapper in ScriptManager.

Please see the [Samtools sort tool](http://www.htslib.org/doc/samtools-sort.html) or the [Picard SortSam tool](https://broadinstitute.github.io/picard/command-line-overview.html#SortSam).



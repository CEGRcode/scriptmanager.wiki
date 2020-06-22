
A variety of standard file formats including BAM/GFF/BED/CDT are used by the ScriptManager tools along with some custom file formats. Below is some info on the expected formats and specifications of the files used by ScriptManager.

# BAM

The binary form of SAM file format, this is one of the most common formats used by ScriptManager. It's the output of aligners when aligning reads to a reference sequence. See Samtools documentation  or the documentation from the alignment tool for [specification info](https://samtools.github.io/hts-specs/).

# BED

0- or 1-indexed...

# GFF

The GTF/GFF/GFF3 file specifications are documented in several places around the the bioinformatics community. See Ensembl for [specification info](https://useast.ensembl.org/info/website/upload/gff3.html).

Importantly note that both the start and end are 1-indexed and inclusive.

# CDT

Although this  is a standard file format, it is perhaps less familiar among bioinformaticians. 

# Matrix format (custom for these tools)

The output from TagPileup is the format for the matrix format


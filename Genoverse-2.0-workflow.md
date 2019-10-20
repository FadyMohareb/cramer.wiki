## Genoverse 2.0 workflow

Genoverse 2.0 consists of multiple web pages backed by a node server, and
a mongo database. It provides a number of web pages to assist with
setting up and visualising genomic tracks (**Fig. 1**), with the actual
genome browser page as the main gateway for the program. It is made up
of a set of tracks – horizontal sections of the browser which display
features, such as genes or variants, – which share the same start and
end position. These features can either be fetched from Ensembl or
extracted from a local or FTP file. Currently, the browser
supports the following types of data files: FASTA, BED, BIGBED, BAM,
WIG, BIGWIG, GFF, GFF3, GTF, VCF and RSEM genes.results. In addition,
Genoverse has a series of plugins which add extra functionalities.

The plugins and tracks can be configured on the instance webpage. An
instance is a combination of a chosen genome, a choice of the plugins to
implement, and a selection of the tracks to visualize; that will be
displayed in the browser. The genome data could be obtained from a local
file or through Ensembl database.

![Workflow](https://github.com/FadyMohareb/genoverse/blob/master/Wiki/Images/image001.png)

*Fig.1. Diagram of the relation between the multiple webpages that form*
*Genoverse 2.0.*



The welcome webpage allows registered users to create new instances or
view and modify already existing instances. Non-registered users are
still able to view and explore existing instances however they do not
have the right to create or modify instances. Our intention is not to
provide the system users with means to register and add their own
instances; instead, this functionality is reserved to the genome browser
administrator (or group of administrators) to manage, on behalf of the
research group. The reasoning behind this is to control the size of the
database and storage space on the deployment server, by preventing the
users uploading duplicating genome files and/or large bam files which
may result in running out of disk space quite quickly with genomic data.
Since all the webpages are connected to an external server and a
database, the data that is introduced from any device is stored in the
database and is readily accessible from any other device.

## File requisites

The numerous file types that the genome browser can support must adhere
to certain formatting rules. Any of the changes that are required to
convert the files into compatible files are to be carried out by the
user prior to loading them into the web application. The requirements
for compatibility for each file type are the following:

  - **GFF, VCF, and BED:** These files must be gzipped and indexed using
    tabix with the index file in the same directory \[1\]. The program
    will be able to automatically distinguish the characteristic
    chromosome IDs from the full chromosome names of the file, as long
    as the IDs are at the end of the name (for example SL2.50ch**01**).

  - **FASTA:** These files must be indexed using faidx with the index
    file in the same directory \[2\], and the chromosome names have to
    be formatted as chr\[num\] (for example chr**1**).

  - **RSEM genes.results:** Matching gene IDs should be included in the
    GFF file that is loaded with this file format as the genomic
    coordinates of the genes will be fetched from it.

  - **Genomic BAM:** These files must be gzipped and indexed with
    SAMtools with the index file in the same directory \[2\]. Like with
    tabix indexed files, the program will be able to automatically
    distinguish the characteristic chromosome IDs from the full
    chromosome names of the file, as long as the IDs are at the end of
    the name (for example SL2.50ch**01**). This can be pre-processed
    using the "processingBAM.sh" script.

  - **read coverage BIGWIG:** These files can be made compatible with
    Genoverse 2 by using the "processingBAM.sh" script that is included
    with the program. This script automates the steps to configure the
    BAM file and generate a BIGWIG file for FTP loading, which can be
    loaded into the program.
    
    The script can be executed by typing `./processingBAM.sh input.bam` in
    a Linux terminal, and following the instructions that will be
    prompted on the screen.
    
    Beware that for using the script and loading the file via FTP
    correctly the chromosome IDs must be at the end of the chromosome
    name (for example SL2.50ch01) as indicated for previous files. The
    script requires the following tools to be fully executed: samtools,
    bam2wig, and ucsc-wigtobigwig (installed through `bioconda`) \[3\].
    Any BIGWIG that follows this format can be used.

In addition to this, local files can be dragged and dropped in the
genome browser window. The drag-and-drop action is available for the
following types of files, with the prerequisite that their indexed file
is also stored in the same location: **GFF, GFF3, GTF, VCF, BED, BIGBED,
WIG, BIGWIG** and **BAM** files can all be dragged and dropped into the
user interface but their format is restricted to chromosome numbers
formatted as chr\[num\] or \[num\] (for example chr**01** or **1**).
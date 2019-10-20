## Tracks

Currently, Genoverse 2.0 has sixteen different tracks available that can
be divided into three groups: **Standard** tracks, **Ensembl** tracks,
and **File** tracks.

There are two **Standard** tracks which can work without the need to
fetch data from Ensembl or upload a file:

  - <span class="underline">Scalebar:</span> Displays a bar which
    provides information regarding the current position in the
    chromosome.

  - <span class="underline">Chromosome:</span> Displays the karyotype of
    the selected chromosome.

The **Ensembl** tracks are only available when the user chooses a genome
from the Ensembl database. There are three Ensembl tracks:

  - <span class="underline">Ensembl Genes:</span> Fetches data from
    Ensembl and displays the genes that are present in the chosen
    chromosome positions. It also displays a legend for each gene.

  - <span class="underline">Ensembl Sequence:</span> Fetches data from
    Ensembl and displays the nucleotide sequence of the chromosome. Each
    base has a different colour assigned. Adenine (A) is green, Thymine
    (T) is red, Cytosine (C) is blue, and Guanine (G) is yellow.

  - <span class="underline">SNP Database:</span> Fetches data from
    Ensembl and displays the single nucleotide polymorphisms (SNPs)
    present for the selected positions of the chromosome. It also
    displays a legend.

The **File** tracks work in a different way to the others. A user can
generate multiple tracks of each type with a name, a short description,
and an URL or file path to the file that the user wants to display on
the browser. Each track type has different configurable properties, such
as the threshold for example, due to the nature of the file. Each track
type can be individually activated, deactivated and any tracks created
can be removed. There are eight **File** tracks available:

  - <span class="underline">FASTA sequence:</span> Displays the
    chromosome sequence from a FASTA file.

  - <span class="underline">BED Annotation:</span> Displays the
    positions and details of annotation from a BED file.

  - <span class="underline">Genomic BAM Transcripts:</span> Displays the
    sequences of reads from a genomic BAM.

  - <span class="underline">BIGWIG Graph:</span> Displays the contents
    of a BIGWIG file as a graph.

  - <span class="underline">GFF Genes:</span> Displays a GFF file with
    all the components forming a gene with exons and introns
    represented.

  - <span class="underline">VCF Variants:</span> Displays the position
    of each variation and whether they are higher or lower than the
    quality threshold set. Requires a VCF file.

  - <span class="underline">SNP Density Graphs:</span> Displays the
    density of SNPs over a range of positions. Requires a VCF file.

  - <span class="underline">Gene Expression Graphs:</span> Displays the
    predicted counts at the position of each gene.

Finally, there is an additional track available within the **File**
tracks, called **Custom** track. A **Custom** track must be written as a
JavaScript object, which will be implemented into the program. There is
no limit to the number of **Custom** tracks a user can create.

## Plugins

Table 1. provides a summary and short description of the plugins
available in Genoverse 2.

**Table 1. Plugins included in Genoverse 2.**

<table>
<thead>
<tr class="header">
<th><strong>Plugin</strong></th>
<th><strong>Implements:</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Karyotype</td>
<td><ul>
<li><p>An ideogram of the selected chromosome on the top of the browser.</p></li>
<li><p>A marker on the ideogram that reports the current position in the chromosome. This marker can be dragged and resized, which will update the positions of the tracks to match the positions of the markers.</p></li>
</ul></td>
</tr>
<tr class="even">
<td>Track Controls</td>
<td><ul>
<li><p>An additional menu in each track which provides the option to display info about the track, or to delete it.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td>Resizer</td>
<td><ul>
<li><p>A handler at the bottom of each track that can be vertically dragged to resize the track.</p></li>
</ul></td>
</tr>
<tr class="even">
<td>Focus Region</td>
<td><ul>
<li><p>A button on the control panel that resets the start and end positions currently displayed to the default ones of the instance.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td>Tooltips</td>
<td><ul>
<li><p>A button that displays a brief description of each element in the genome browser.</p></li>
</ul></td>
</tr>
<tr class="even">
<td>Select Chromosome</td>
<td><ul>
<li><p>A button that displays a list of all the chromosomes for the visualised genome. A chromosome can be displayed by clicking on the chromosome number on the list.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td>Search</td>
<td><ul>
<li><p>A button that displays a pop-up window which provides the option to search by gene name, gene position, gene name AND position, or ENSEMBL id in the currently displayed chromosome.</p></li>
</ul></td>
</tr>
<tr class="even">
<td>File Drop</td>
<td><ul>
<li><p>Allows users to drag and drop a file -in a format supported by Genoverse 2- directly into the browser and display it.</p></li>
</ul></td>
</tr>
</tbody>
</table>

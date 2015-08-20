#### Using Easyfig from the command-line

##### Usage 

```$ Easyfig.py -o figure.bmp [additional options] GenBank/EMBL/fasta GenBank/EMBL/fasta GenBank/EMBL/fasta ...```

This script should work on 1 to an infinite amount of GenBank/EMBL files
(given enough memory)

Adding 2 integers after the annotation file will use that subregion of the annotation file to draw the figure. Adding a R after the annotation file will reverse compliment it.

**WARNING: Will overwrite output file without warning.**

**GenBank or EMBL file must have source line, or DNA sequence present to determine length. DNA sequence must also be present to automatically generate BLAST comparisons.**

*Example of source lines:*

Genbank:

``` source 1..<sequence length>```

EMBL:

```FT source 1..<sequence length>```

If no additional arguments are given only 'CDS' features will be drawn

Options:

**-o \<path/to/file.bmp\>** 

Specify output file. \<REQUIRED!\>

**-blastn** 

Generate blastn files automatically. Requires blastall or blast+
in the path, Annotation file must have nucleotide sequence. \[Default\]

**-tblastx**

Generate tblastx files automatically. Requires blastall or
blast+ in the path, Annotation file must have nucleotide sequence.

**-blast\_files**

List of previously generated blast files, ordered. Query
must be annotation file on top, reference annotation file on bottom.

**-svg** 

Create Scalable Vector Graphics (svg) file instead of bmp.

**-filter**

Filter small blast hits or annotations (\< 4 pixels wide). \[off\]

##### GENERAL OPTIONS:

**-width \<int\>**

width of figure in pixels. \[5000\]

**-ann\_height \<int\>**

height of annotations in figure (pixels). \[50\]

**-blast\_height &lt;int&gt;**

height of blast hits in figure (pixels). \[100\]

**-f1 &lt;T/F&gt;**

draw colour gradient figure for blast hits. \[F\]

**-f2 &lt;int&gt;**

draw scale figure &lt;int&gt; base pairs long. \[0\]

**-uncomp &lt;T/F&gt;**

Do not compress figure. \[F\]

**-f &lt;string&gt; \[r g b\] \[arrow/rect/pointer/frame\]**

Draw features of type &lt;string&gt; (case sensitive) in the color r g b
with illustration type arrow, rectangle, pointer or frame. Default: light
blue arrows.

EXAMPLE: ```-f CDS 255 0 0 rect``` will draw all CDS features as a red
rectangle.

If none specified Easyfig automatically draws CDS features as light blue arrows.

If you want a figure with no features drawn use -f F

**-glt &lt;int&gt;**

Genome line is &lt;int&gt; pixels thick \[5\]

**-exont &lt;int&gt;**

exon lines joining introns are &lt;int&gt; pixels
thick. \[1\]

**-genet &lt;int&gt;**
outline of features is &lt;int&gt; pixels thick. \[1\]

**-aln &lt;best/left/right/centre&gt;**

Alignment of genomes \[centre\]

\<best\> aligns feature file perpendicular to best blast hit.

**-legend &lt;single/double/top/bottom/both/None&gt;**

Single: Gene names in single column

Double: Gene names in two columns

Top: Top feature file genes labelled above figure

Bottom: Bottom feature file genes labelled below figure

Both: Top and bottom feature files genes labelled above and below genome.

None: No legend or gene labelling &lt;default&gt;

**-leg\_name \<string\>**

Where to get feature name from \[gene\]

##### BLAST OPTIONS:

**-e &lt;float&gt;**

maxmimum e value of blast hits to be drawn. \[0.001\]

**-i &lt;float&gt;**

minimum identity value of blast hits to be drawn. \[0\]

**-min\_length &lt;int&gt;**

minimum length of blast hits to be drawn. \[0\]

**-blast\_col &lt;red/blue&gt;**

changes blast hits to gradient of red or blue

Alternitively &lt;int1 int2 int3 int4 int5 int6&gt; defines color
gradient for blast hits

worst blast hit reported will be color int1 int2 int3 where int 1 2 3 is
the RGB of color range\[0-255\] 100% identity blast hits will be color
int4 int5 int6

\[default 20 20 20 175 175 175\] &lt;gray&gt;

**-blast\_col\_inv \<int1 int2 int3 int4 int5 int6\>**

Set if you want colour for inverted blast hits to be different.

**-bo &lt;T/F&gt;**

outline of blast hits. \[T\]

##### GRAPH OPTIONS

**-G &lt;GCContent/GCSkew/Coverage/Custom \[filename\]&gt;**

Plot GC Content, GC Skew, Coverage or Custom graph. if Coverage or
Custom filename for ace or custom file needs to be provided. Details on how to make custom graph files in manual.

**-wind\_size &lt;int&gt;**

Window size for calculating GC content/GC skew. \[1000\]

**-step &lt;int&gt;**

Step size for calculating GC content/GC skew. \[1000\]

**-line &lt;T/F&gt;**

Draw graph as a line graph. \[T\]

**-axis\_t \<int\>**

Thickness of X axis (pixels). \[1\]

**-pos\_col &lt;int int int&gt;**

RGB colour of positive values in graph. \[Red\]

**-neg\_col &lt;int int int&gt;**

RGB colour of negative values in graph. \[Blue\]

**-g\_height &lt;int&gt;**

height of graph in pixels. \[50\]

**-gap \<int\>**

gap between graph and annotations. \[10\]

**-y\_max \<int\>**

Maximum y value \[Default: max Y calculated.\]

##### EXAMPLES:

```Easyfig.py -filter -o outfile.bmp genbank1.gbk genbank2.gbk genbank3.gbk```

Easiest way to generate a simple comparison file between three (or more)
annotation files. Shows CDS features as red arrows.

```Easyfig.py -o outfile.bmp -e 0.00001 -f gene frame 0 0 255 -G GCContent ann1.embl ann2.gbk ann3.gbk ann4.embl```

Generate a blastn comparison between 4 annotation files, Display genes
as blue arrows in frame. Only report blast hits under 0.00001 expect
value. Display the GC content of each file as a graph.

```Easyfig.py -tblastx -o outfile.svg -svg ann1.embl 1 10000 ann2.embl 1 10000 R```

Show a tblastx comparison of the first 10000 base pairs of ann1.embl and
ann2.embl

Reverse compliment ann2.embl. Writes as a SVG file.
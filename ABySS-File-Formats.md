Adj
===

Sequence overlap graph in ABySS *adj* (adjacency) format

AGP
===

[NCBI GenBank Accessioned Golden Path][agp]

CSV
===

Tabular data in [Comma-separated values][csv] format

Dist
====

Distance estimates in ABySS *dist* format (similar to *adj* format)

Dist.dot
========

Distance estimates in [Graphviz dot][dot] format

Dot
===

Sequence overlap graph in [Graphviz dot][dot] format

FA
==

Contig and scaffold sequences in [FASTA][fasta] format

Hist
====

A histogram of the fragment size distribution in [tab-separated values][tsv] format, without a header

| Column | Description   |
|--------|---------------|
| 1      | Fragment size |
| 2      | Count         |

+ Positive fragment sizes are oriented forward-reverse (FR).
+ Negative fragment sizes are oriented reverse-forward (RF).

MD
==

Reports in [Markdown][md] format

Path
====

Scaffolds in ABySS PATH format

If the line is composed of a single identifier, the specified contig is removed from the assembly. Otherwise, the first column of the line is the ID of the new scaffold, and the remainder of the line is a sequence of contig IDs and their orientation.

SAM
===

Reads aligned to contig/scaffold sequences in [Sequence Alignment/Map][sam] format

Stats
=====

Statistics of contig/scaffold contiguity in [TSV][tsv], [CSV][csv] and [Markdown][md] formats

Tab
===

Tabular data in [tab-separated values][tsv] format, including a one-line header

[agp]: http://www.ncbi.nlm.nih.gov/projects/genome/assembly/agp/AGP_Specification.shtml
[csv]: https://en.wikipedia.org/wiki/Comma-separated_values
[dot]: http://www.graphviz.org/content/dot-language
[fasta]: https://en.wikipedia.org/wiki/FASTA_format
[md]: https://help.github.com/articles/markdown-basics
[sam]: http://samtools.sourceforge.net/SAMv1.pdf
[tsv]: https://en.wikipedia.org/wiki/Tab_separated_values
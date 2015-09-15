![](https://github.com/mjsull/Contiguity/blob/gh-pages/images/image3.png)

Flowchart of possible workflows, for videos illustrating the uses of
Contiguity please visit <https://mjsull.github.io/Contiguity> (more
videos to come).

FASTG (Spades) and GFA graph formats are now supported.

### 2.1.1 Example workflow for finishing PacBio HGAP Assembly

1.  Load a multiFASTA file of the assembly by selecting “Load Assembly”
    from the file menu

2.  View the assembly by selecting “View Assembly” from the “View” menu,
    ensure “All” is selected in the dropdown box next to “Contigs to
    view:”

3.  To identify spurious contigs perform a self-comparison between
    contigs using the “Self-comparison tool” from the “View” menu.
    Phenomena such as prophage tail fibre allele switching can cause
    contig breaks and spurious contig to form. Remove small contigs that
    align internally to larger contigs from the assembly.

4.  To identify plasmids and reconstruct the chromosome perform
    another self-comparison. This time ensure the “show intra contig
    hits” and “only show edge hits” checkboxes are ticked. Show
    intra-contig hits will allow us to identify circularising contigs
    and “only show edge hits” will treat the resulting comparison as a
    graph so when scaffolds are made it will remove overlapping edges.

5.  Identify circularising contigs and write to individual FASTA files
    remove contig from canvas once written.

6.  Order and reorientate the remaining contigs, choose “Select All”
    from the tools menu.

7.  Check order and orientation of contigs is correct in the Contig list
    and then select “Write to FASTA” from the tools menu.

8.  Map reads back to output contigs using your favourite read mapper to
    confirm new assembly.

### 2.1.2 Example workflow for ordering contigs and scaffolding regions of difference in a bacterial assembly (Illumina)

1.  Create Contiguity-CAG using the command-line or GUI.

2.  Load CAG by selecting “Load Assembly” from the “File” menu.

3.  Generate sequence alignment by selecting “Create comparison” from
    “File” menu and selecting the FASTA file of a reference.

4.  View the graph and comparison by selecting “View assembly” from the
    “View” menu, select “BLAST” in contigs to view.

5.  Order and orientate contigs in the Canvas, contigs can be reverse
    complemented and duplicated by right clicking on a contig and
    selecting “Reverse” or “Duplicate” from the context driven menu.

6.  Identify gaps in the assembly, adjacent contigs that are not
    connected by an edge. These are caused by gaps in sequence coverage
    or insertion elements.

7.  To identify potential insertion sequence double click the two
    contigs adjacent to the gap and select “Find paths” from the “Tools”
    menu, then select ok.

8.  This can also be done manually by selecting “add” or “move” contigs
    from “To” or “From” in the context driven menu created by right
    clicking on the contig.

9.  Repeat for entire chromosome.

10. Choose “Select all” from the “Tools” menu.

11. Choose “Write to FASTA” from the “Tools” menu.

12. Proceed to annotation.

### 2.1.3 Example workflow for finding passenger genes of a transposon with long terminal repeats (LTRs) in a bacterial genome (Illumina)

1.  Create Contiguity-CAG using the command-line or GUI.

2.  Load CAG by selecting “Load Assembly” from the “File” menu.

3.  If the LTR contig has been identified select “Add contig” from
    “View menu”.

4.  Alternatively a multiFASTA of potential LTRs can be compiled and LTR
    contigs can be identified by generating a comparison to this file.

5.  Double click on transposon and select “Find paths” from the
    “Tools” menu.

6.  Check “Find all paths” and reduce “Max bp” to the maximum bases
    predicted for passenger genes.

7.  Select “Ok”.

8.  Arrange contigs (Duplicate LTR) and create scaffolds if needed.

### 2.1.4 Example workflow for finding plasmids in bacterial assembly (Illumina)

1.  Create Contiguity-CAG using the command-line or GUI.

2.  Load CAG by selecting “Load Assembly” from the “File” menu.

3.  Generate sequence alignment by selecting “Create comparison” from
    “File” menu and selecting the FASTA file of a reference.

4.  View the graph by selecting “View assembly” from the “View” menu,
    select filter from the drop down menu next to “Contigs to view” and
    then click “Ok”.

5.  Too add contigs that may be shared by the plasmid and chromosome
    choose “Select all” from the tools menu and then select “Find paths”
    and click “Ok”.

6.  Order contigs so that contigs that share an edge are adjacent, there
    will be multiple ways to order contigs. Duplicate contigs where
    necessary by right-clicking on the contigs and selecting duplicated
    form the context-driven menu.

7.  Create scaffolds of the potential plasmid by selecting “Write to
    FASTA” from the “Tools” menu.

8.  These scaffolds can then be used to design primers to confirm
    presence and arrangement of contigs of the plasmid.
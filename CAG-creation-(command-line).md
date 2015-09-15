Contig adjacency graphs can also be created from the command line

USAGE: Contiguity.py -cl -c &lt;contig\_file.fa&gt; -fq
&lt;read\_file.fq&gt; -o &lt;output\_folder&gt;

contig file: FASTA file of contigs or scaffolds

read file: Interleaved fastq file - read1\_left, read1\_right,
read2\_left etc... orientated as such --&gt; &lt;--

output folder: folder to put output files in, can and will overwrite
files in this folder, will create folder if folder doesn't exist

Only other option to keep in mind is -rl if the read length is not 101bp

optional arguments:

-h, --help show this help message and exit

-co CONTIG\_FILE, --contig\_file CONTIG\_FILE

fasta file of assembled contigs or scaffolds

-rf READ\_FILE, --read\_file READ\_FILE

read file

-o OUTPUT\_FOLDER, --output\_folder OUTPUT\_FOLDER

output folder

-k KMER\_SIZE, --kmer\_size KMER\_SIZE

k-mer size for finding adjacent contigs \[31\]

-max\_d MAX\_DISTANCE, --max\_distance MAX\_DISTANCE

maximum distance apart in the de bruijn graph for

contigs to count as adjacent \[300\]

-kmer\_a KMER\_AVERAGE, --kmer\_average KMER\_AVERAGE

All k-mers above half this value will be traversed

\[auto\]

-kmer\_c KMER\_CUTOFF, --kmer\_cutoff KMER\_CUTOFF

cutoff for k-mer values \[auto\]

-ov OVERLAP, --overlap OVERLAP

minimum overlap to create edge \[kmer\_size-1\]

-rl MIN\_READ\_LENGTH, --min\_read\_length MIN\_READ\_LENGTH

Minimum read length \[75\]

-max\_mm MAX\_MISMATCH, --max\_mismatch MAX\_MISMATCH

maximum number of mismatches to count overlap \[2\]

-lo LONG\_OVERLAP\_IDENT, --long\_overlap\_ident LONG\_OVERLAP\_IDENT

minimum percent identity to create an edge where there

is a long overlap \[85\]

-mp MINIMUM\_PAIRS\_EDGE, --minimum\_pairs\_edge MINIMUM\_PAIRS\_EDGE

Minimum pairs to create edge \[2\]

-is MAX\_INSERT\_SIZE, --max\_insert\_size MAX\_INSERT\_SIZE

Upper bound on insert size \[600\]

-cl, --command\_line Run contiguity in command line mode

-no, --no\_overlap\_edges

Don't get overlap edges

-nd, --no\_db\_edges Don't get De Bruijn edges

-np, --no\_paired\_edges

Don't get paired-end edges

-km, --khmer Don't use khmer for De Bruijn graph contruction (not

recommended)
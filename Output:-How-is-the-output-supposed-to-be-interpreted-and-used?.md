# Output
#### Output Files: Bed12, TSV, and TXT.
#### This section is dedicated to explaining the outputs.
I will break down each output that is possible to generate from FLAME. <br> Remember that **not** all outputs are mandatory and the output depends on the presence of various flags. <br> Most notably <code> -B [Shortread.bam] </code>, <code> -R [Reference.fasta] </code>, and <code> --verbose </code>. <br> Also, since the user can input any prefix for the output files, the term <code>[Prefix]</code> will denote the users choice of prefix.

<details>
   <summary>1. <code>[Prefix].Reference.txt</code>:</summary>
   <p> 
<ul>
<li> This file is the standard output reference file that is produced when specifying the <code>--verbose</code> flag.
<li> Due to the fact that these files are simple extractions, they should be very similar to the input files with examples given for the <code>[Prefix].Reference.txt</code>: <br>
<img src="https://github.com/marabouboy/Assets/blob/main/OUTPUTREFERENCE.png" alt="<-----ERROR----->Example of the reference output.">
<ul>
<li> The first column  will denote the internal naming system of FLAME. 
<li> The second column will denote the exon chromosome/reference genome if one wishes for the implementation of FLAME in multi-chromosomal and/or multi-organism reference GTF file.
<li> The third column will denote the exon starting position.
<li> The fourth column will denote the exon length.
<li> the fifth column will denote the exon ending position.
</ul>
</p>
</details>

<details>
   <summary>2. <code>[Prefix].Annotated.bed</code> and <code>[Prefix].Incongruent.bed</code>:</summary>
   <p> 
<ul>
<li> Both of the files are simply sorted and filtered versions of the input bed12 file. <br> 
This file is mainly there if further independent analysis is required and the raw bed12 reads are necessary inputs for whichever software, program and/or script the user wants to use.
<li> Due to the fact that these files are simple extractions, they should be very similar to the input files with examples given for the:
<ul>
<li> <code>[Prefix].Annotated.bed</code>:
<img src="https://github.com/marabouboy/Assets/blob/main/CORRECT.png" alt="<-----ERROR----->Example of the correct/annotated bed12 output.">
<li> <code>[Prefix].Incongruent.bed</code>
<img src="https://github.com/marabouboy/Assets/blob/main/FAULTY.png" alt="<-----ERROR----->Example of Nanopore long-read sequencing reads">
</ul>
</p>
</details>

<details>
   <summary>3. <code>[Prefix].AnnotatedTrans.txt</code> and <code>[Prefix].IncongruentTrans.txt</code>:</summary>
   <p>
<ul>
<li> The files will looks slightly different dependent on if one uses the <code>[Prefix].AnnotatedTrans.txt</code> or <code>[Prefix].IncongruentTrans.txt</code>.
<ul> 
<li> If one uses the <code>[Prefix].AnnotatedTrans.txt</code> then each element (line) represent the combination of exons, of which the specifications can be found within the <code>[Prefix].Reference.txt</code>:
<img src="https://github.com/marabouboy/Assets/blob/main/ANNOTATEDTRANS.png" alt="<-----ERROR----->Example of translated annotated output">
<li> If one uses the <code>[Prefix].IncongruentTrans.txt</code> then each element (line) represent the combination of exons, with the exeption when there is a number range, e.g. <code>134465 - 134472</code>. <br>
This represent the possible novel exon that does not conform with the established exons in the <code>[Prefix].Reference.txt</code>. 
<img src="https://github.com/marabouboy/Assets/blob/main/INCONGRUENTTRANS.png" alt="<-----ERROR----->Example of translated incongruent output">
</ul>
</p>
</details> 

<details>
   <summary>4. <code>[Prefix].Annotated.tsv</code> and <code>[Prefix].IncongruentTrans.tsv</code>:</summary>
   <p>
<ul>
<li> The files will looks slightly different dependent on if one uses the <code>[Prefix].QuantAnnotated.tsv</code> or <code>[Prefix].QuantIncongruent.tsv</code>.
<ul> 
<li> If one uses the <code>[Prefix].QuantAnnotated.tsv</code> then each element (line) represent a splice variant permutation:
<img src="https://github.com/marabouboy/Assets/blob/main/ANNOTATEDTRANS.png" alt="<-----ERROR----->Example of translated annotated output">
<ul>
<li> The first column will denote the quantification count in absolute numbers of the splice variant permutation.
<li> The second column will denote the length of the splice variant permutation which is based on the <code>[Prefix].Reference.txt</code>.
<li> The third column will denote the number of exons that the selected specific splice variant permutation contains.
<li> The fourth column will denote the isoform or combination of exons that constitute the specific splice variant permutation. <br>
This can then be translated with the <code>[Prefix].Reference.txt</code>.
</ul>
<li> If one uses the <code>[Prefix].QuantIncongruent.tsv</code> then the file is slightly more streamline as compared to its incongruent counterpart. <br> 
Each element (line) represent the a splice variant permutation:
<img src="https://github.com/marabouboy/Assets/blob/main/INCONGRUENTTRANS.png" alt="<-----ERROR----->Example of translated incongruent output">
<ul>
<li> The first column will denote the quantification count in absolute numbers of the splice variant permutation.
<li> The second column will denote the isoform or the combination of exons that constitute the specific splice variant permutation. <br>
A special note goes to the number range, e.g. <code>156464 - 156741</code>. <br>
This represents the possible novel exon that does not conform with the established exons in the <code>[Prefix].Reference.txt</code>. 
</ul>
</p>
</details> 

<details>
   <summary>5. <code>[Prefix].PotentialSplice.tsv</code>:</summary>
   <p>
<ul>
<li> This <code>[Prefix].PotentialSplice.tsv</code> is one of the main output files and central for the detection of possible novel exons and splice sites:
<img src="https://github.com/marabouboy/Assets/blob/main/POTENTIALSPLICE.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads">
<ul>
<li> The first column will denote the genomic/chromosomal position within your organism. <br>
Do note that most of the position comes in sets of four positions, each increasing with the position with an increment of a single nucleotide. <br> 
This is by design due to the variance function. <br> 
The user needs to decide on which of the four positions is the most correct.
<li> The second column will denote the number of individual nanopore long-read sequencing reads that are supporting the existence of the specific, potentially novel, splice site signal.
<li> The third column will denote the percentage of supporting nanopore long-read sequencing reads as compared to <strong><ins>the total number of long-read sequencing reads that have been classified as inconguent</ins></strong> (<code>[Prefix].Incongruent.bed</code>). <br>
Notice that in the example, there is no splice site signal that is below 1% as this is the standard percentage threshold. <br>
Though do remember that this threshold is customizable to the user's liking.
<li> <strong>*Optional*</strong>: The fourth column will denote the presence of adjacent canonical splice site dinucleotides (GU/AG). <br> There are four outcomes: "<strong>None</strong>", "<strong>GU</strong>", "<strong>AG</strong>", and "<strong>Both</strong>". 
<ul>
<li> "<strong>None</strong>" denotes the absence of either of the canonical dinucleotides.
<li> "<strong>GU</strong>"/"<strong>AG</strong>" denotes the presence of the canonical "GU" splice donor dinucleotide or the "AG" splice acceptor dinucleotide, respectively
<li> "<strong>Both</strong>" denotes the presence of both a canonical "GU" dinucleotide signal upstream from the designated genomic position as well as a "AG" dinucleotide signal downstream from the designated genomic position.
</ul>
Do note that this column will only be present if one also inputs the <a href="https://github.com/marabouboy/FLAME/wiki/Additional-files%3A-How-are-my-short-read-and-or-fasta-files-supposed-to-be-formatted-or-formulated%3F">fasta reference sequence of ones target organism</a> using the <code> -R [Reference.fasta] </code> flag.
<li> <strong>*Optional*</strong>: The fifth column will denote the number of short-read sequences supporting the specific splice site signal, in absolute numbers. <br>
<strong>N/A</strong> denotes that any short-read support for the splice site are not available essentially meaning 0 supporting short-read sequences. <br>
Do note that this column will only be present if one also inputs the <a href="https://github.com/marabouboy/FLAME/wiki/Additional-files%3A-How-are-my-short-read-and-or-fasta-files-supposed-to-be-formatted-or-formulated%3F">short-read sequencing files</a> using the <code> -B [Shortread.bam] </code> flag.
</ul>
</p>
</details> 

<details>
   <summary>6. <code>[Prefix].AdjacencyAnnotated.tsv</code>:</summary>
   <p>
<ul>
<li> This <code>[Prefix].AdjacencyAnnotated.tsv</code> is the central for analyzing the exon connectivity of the sequencing reads that follow the established reference:
<img src="https://github.com/marabouboy/Assets/blob/main/ADJACENCYANNOTATED1.png" alt="<-----ERROR----->Example of the Adjacency Matrix output, step 1"> 
<ul>
<li> The file generated is a large table (in .tsv format) where the column represent the exon donor site and the rows represent the exon acceptor site:
</ul>
<br>
<li> This figure is the same table generated as above. <br>
However, this version has the <code>[Prefix].Reference.tsv</code> added as well as having certain sections highlighted which I will go through chronologically:
<img src="https://github.com/marabouboy/Assets/blob/main/ADJACENCYANNOTATED2.png" alt="<-----ERROR----->Example of the Adjacency Matrix output, step 2"> 
<ol>
<li> 1: Highlight 1 denotes the actual absolute numerical value of exon connectivity. <br>
This example also happens to have the highest value out of any exon connections, (e.g. <strong>112184</strong>).
<li> 2: Highlight 2 denotes the exon acceptor (Where the exon connects <u><strong>to</strong></u>).
<li> 3: Highlight 3 denotes the exon donor (Where the exon connects <u><strong>from</strong></u>).
<li> 4: Highlight 4 denotes the reference file that one should use to get the exact genomic position.
</ol>
<li> The optimal method for interpreting the adjacency matrix, specifically the Annotated Adjacency Matrix, is to start with your column (Exon donor, Highlight 3) and see the breakdown and quantification of each row (Exon acceptor, Highlight 2). Use the value (Highlight 1) and translate using the reference file (Highlight 4).
</ul>
</p>
</details> 

<details>
   <summary>7. <code>[Prefix].AdjacencyIncongruent.tsv</code>:</summary>
   <p>
<ul>
<li> ASDF
<li> FDSA:
<img src="https://github.com/marabouboy/Assets/blob/main/BED12.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads, in bed12 format">
</ul>
</p>
</details> 

<details>
   <summary>8. <code>[Prefix].RawRanges.tsv</code>:</summary>
   <p>
<ul>
<li> This output is optional as it requires the verbose (<code>--verbose</code>) flag option:
<img src="https://github.com/marabouboy/Assets/blob/main/RAWRANGES.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads, in bed12 format">
<li> This list is simply a list showing the genomic ranges at which a possible novel exon might exist.
</ul>
</p>
</details> 

<details>
   <summary>9. <code>[Prefix].ShortreadSplice.tsv</code>:</summary>
   <p>
<ul>
<li> This output is optional as it requires both the input of short-read sequencing data (<a href="https://github.com/marabouboy/FLAME/wiki/Additional-files%3A-How-are-my-short-read-and-or-fasta-files-supposed-to-be-formatted-or-formulated%3F">Short-read sequencing</a>) as well as specifying the verbose (<code>--verbose</code>) flag option:
<img src="https://github.com/marabouboy/Assets/blob/main/SHORTREADSPLICE.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads, in bed12 format">
<ul>
<li> The first column will denote the genomic position, in other words, where the in the genome the splice was found.
<li> The second column will done the number of short-read sequencing reads containing a splice signal at that specific genomic location. <br> 
The number shown are absolute numbers.
</ul>
</ul>
</p>
</details> 
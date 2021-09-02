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
<li> Both of the files are simply sorted and filtered versions of the input bed12 file. This file is mainly there if further independent analysis is required and the raw bed12 reads are necessary inputs for whichever software, program and/or script the user wants to use.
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
<li> If one uses the <code>[Prefix].IncongruentTrans.txt</code> then each element (line) represent the combination of exons, with the exeption when there is a number range, e.g. <code>134465 - 134472</code>. This represent the possible novel exon that does not conform with the established exons in the <code>[Prefix].Reference.txt</code>. 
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
<li> The fourth column will denote the isoform or combination of exons that constitute the specific splice variant permutation. This can then be translated with the <code>[Prefix].Reference.txt</code>.
</ul>
<li> If one uses the <code>[Prefix].QuantIncongruent.tsv</code> then the file is slightly more streamline as compared to its incongruent counterpart. Each element (line) represent the a splice variant permutation:
<img src="https://github.com/marabouboy/Assets/blob/main/INCONGRUENTTRANS.png" alt="<-----ERROR----->Example of translated incongruent output">
<ul>
<li> The first column will denote the quantification count in absolute numbers of the splice variant permutation.
<li> The second column will denote the isoform or the combination of exons that constitute the specific splice variant permutation. A special note goes to the number range, e.g. <code>156464 - 156741</code>. This represents the possible novel exon that does not conform with the established exons in the <code>[Prefix].Reference.txt</code>. 
</ul>
</p>
</details> 

<details>
   <summary>5. <code>[Prefix].PotentialSplice.tsv</code>:</summary>
   <p>
<ul>
<li> If you've aligned and/or are starting with the processed BAM/.bam aligned sequencing format, my recommendation is to convert the bam-file into a BED12/.bed12 format using <a href="https://bedtools.readthedocs.io/en/latest/">bedtools</a>, as this BED12-file is the main input for FLAME.
<li> According to the developers of bedtools, the transformation into BED12 format requires the use of the bamtobed function and the bed12 flag.
<ol>
<li> bamtobed function: <code> bedtools bamtobed </code>
<li> BED12 flag: <code> -bed12 </code>
<li> Complete command: <code> bedtools bamtobed -bed12 -i [Input.bam] > [Output.bed] </code>
</ol>
<li> Ideally, your BAM/.bam input file should have a formating similar to this:
<img src="https://github.com/marabouboy/Assets/blob/main/POTENTIALSPLICE.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads">
</ul>
</p>
</details> 

<details>
   <summary>6. <code>[Prefix].AdjacencyAnnotated.tsv</code>:</summary>
   <p>
<ul>
<li> ASDF
<li> FDSA:
<img src="https://github.com/marabouboy/Assets/blob/main/BED12.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads, in bed12 format">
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
   <summary>9. <code>[Prefix].RawRanges.tsv</code>:</summary>
   <p>
<ul>
<li> ASDF
<li> FDSA:
<img src="https://github.com/marabouboy/Assets/blob/main/BED12.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads, in bed12 format">
</ul>
</p>
</details> 
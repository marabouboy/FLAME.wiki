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
<img src="https://github.com/marabouboy/Assets/blob/main/OUTPUTREFERENCE.png" alt="Example of the reference output.">
<ul>
<li> The first column  will denote the internal naming system of FLAME. 
<li> The second column will denote the exon chromosome/reference genome if one wishes for the implementation of FLAME in multi-chromosomal and/or multi-organism reference GTF file.
<li>
</ul>
</p>
</details>

<details>
   <summary>2. <code>[Prefix].Correct.bed</code> and <code>[Prefix].Faulty.bed</code>:</summary>
   <p> 
<ul>
<li> Both of the files are simply sorted and filtered versions of the input bed12 file. This file is mainly there if further independent analysis is required and the raw bed12 reads are necessary inputs for whichever software, program and/or script the user wants to use.
<li> Due to the fact that these files are simple extractions, they should be very similar to the input files with examples given for the:
<ul>
<li> <code>[Prefix].Correct.bed</code>:
<img src="https://github.com/marabouboy/Assets/blob/main/CORRECT.png" alt="Example of the correct/annotated bed12 output.">
<li> <code>[Prefix].Faulty.bed</code>
<img src="https://github.com/marabouboy/Assets/blob/main/FAULTY.png" alt="Example of Nanopore long-read sequencing reads">
</ul>
</p>
</details>

<details>
   <summary>3. <code>[Prefix].CorrectTrans.bed</code> and <code>[Prefix].FaultyTrans.bed</code>:</summary>
   <p>
<ul>
<li> If you've basecalled and/or are starting with the raw Fastq/.fq sequencing format, my recommendation is to align the sequences and 
<img src="https://github.com/marabouboy/Assets/blob/main/FASTQ.png" alt="Example of Nanopore long-read sequencing reads">
</ul>
</p>
</details> 

<details>
   <summary>2.5. SAM/.sam format:</summary>
   <p>
<ul>
<li> If you've aligned and/or are starting with the processed BAM/.bam aligned sequencing format, my recommendation is to sort and compress the sam-file into a bam-file. You can also optionally remove secondary reads and supplementary alignment as these reads may skew the results so as to enrich certain splice variants.
<ol>
<li> Filtering of Secondary and Supplementary reads:<br/><code> awk '$2 != 2048 {print $0}' [Input-file.sam] | awk '$2 != 2064 {print $0}' > [Input-Output1.sam] </code>
<li> Sorting and Compression of the reads:<br/> <code> <a href="http://www.htslib.org/">samtools</a> sort [Input-Output1.sam] > [Input-Output2.bam] </code>
<li> Indexing of the file:<br/> <code> <a href="http://www.htslib.org/">samtools</a> index [Input-Output2.bam] </code>
</ul>
</p>
</details> 

<details>
   <summary>3. BAM/.bam format:</summary>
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
<img src="https://github.com/marabouboy/Assets/blob/main/BAM.png" alt="Example of Nanopore long-read aligned sequencing reads">
</ul>
</p>
</details> 

<details>
   <summary>4. BED12/.bed format:</summary>
   <p>
<ul>
<li> If you've already converted the input file into the prerequisite bed12 format, the input file is ready for FLAME
<li> My recommendation is to first test the pipeline by running the program without any additional input files. Refer to the wiki-section regarding <a href="https://github.com/marabouboy/FLAME/wiki/Reference:-How-is-my-reference-supposed-to-be-formatted-or-formulated%3F">reference creation and annotation</a>.
<ol>
<li> FLAME function: <code> ./FLAME -I [Input.bed] -GTF [Reference.gtf]  </code>
</ol>
<li> Ideally, your BED12/.bed input file should have a formating similar to this:
<img src="https://github.com/marabouboy/Assets/blob/main/BED12.png" alt="Example of Nanopore long-read aligned sequencing reads, in bed12 format">
</ul>
</p>
</details> 
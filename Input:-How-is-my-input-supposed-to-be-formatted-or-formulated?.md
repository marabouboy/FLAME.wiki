# Input
#### Input File: Bed12
#### This section is dedicated to explaining the input, bed12.
I will break down the input into four categories depending on how far you have proceeded in the bioinformatical analysis post-sequencing with either a MinION, a GridION, or a PromethION.

<details>
   <summary>1. Fast5/.f5 format:</summary>
   <p> 
<ul>
<li> In the case where you have just initialized the sequencing and your starting point is with the Fast5/.f5 sequencing format, my recommendation is to basecall the file and convert the file into Fastq format.
<li> This is simply done by using the <a href="https://denbi-nanopore-training-course.readthedocs.io/en/latest/basecalling/basecalling.html">guppy</a> software, or any other open-source or proprietary basecalling software, according to the developer's specifications and instructions.
<li> Due to the Fast5/.f5 file being compressed as a default, I would only be able to show compressed files, therefore the figure is omitted.
</ul>
</p>
</details>

<details>
   <summary>2. Fastq/.fq format:</summary>
   <p>
<ul>
<li> If you've basecalled and/or are starting with the raw Fastq/.fq sequencing format, my recommendation is to align the sequences and convert the file into .bam format.
<li> This is easiest done with an established aligner, such as <a href="https://github.com/lh3/minimap2">Minimap2</a>, preferably with these three parameters
<ol>
<li> Splice preset: <code> -x splice </code>
<li> Samtools output format: <code> -a </code>
<li> Removal of secondary alignment: <code> --secondary=no </code>
<li> Complete command: <code> minimap2 -ax splice --secondary=no [Input.fastq] > [Output.sam] </code>
</ol>
<li> Ideally, your Fastq/.fq input file should have a formating similar to this:
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/FASTQ.png" alt="<-----ERROR----->Example of Nanopore long-read sequencing reads">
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
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/BAM.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads">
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
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/BED12.png" alt="<-----ERROR----->Example of Nanopore long-read aligned sequencing reads, in bed12 format">
</ul>
</p>
</details> 
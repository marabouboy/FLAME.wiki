# INPUT
#### Input Additional Files: BAM and/or FASTA
#### This section is dedicated to explaining the additional files: short-read and/or fasta-reference.
Here I will show examples of how to format the additional files, most pertinent for our case, the short-read sequencing files and the fasta-reference.

<details>
   <summary>1. Short-read sequencing:</summary>
   <p> 
<ul>
<li> Optionally, one can add short-read bulk RNA sequencing data and use it to confirm the existence of the splice site signals.
<li> If this is desired, then the input file requires preprocessing to: align the raw sequencing reads; remove possible multi-alignment, supplementary reads, and secondary alignment. This preprocessing is similar to how the <a href="https://github.com/marabouboy/FLAME/wiki/Input:-How-is-my-input-supposed-to-be-formatted-or-formulated%3F">long-read sequencing input</a> under the Fastq and the SAM subsection.
<li> Ideally, the input file is a compressed BAM-file (<code>[Short-read-Input.bam]</code>) formated as following:
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/ShortReadBAM.png" alt="<-----ERROR----->How to format the short-read sequencing data.">
</ul>
</p>
</details>

<details>
   <summary>2. Fasta reference file:</summary>
   <p> 
<ul>
<li> Another additional option is to add the reference genome of your targeted organism for the detection of canonical GU/AG splice site dinucleotides.
<li> My recommendation is to download the reference file from NCBI and have it in standard formating. Standard formating implies that the headers of the chromosomes/organisms are annotated through the use of the <code>\></code> ("more than") symbol while the nucleotide sequences themselves are approximately ~108 nucleotides long (105-110 nt):
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/FASTA1.png" alt="<-----ERROR----->How to format the reference fasta file">
<li> If you want to use multichromosomal organism or an amalgamation reference fasta file containing the reference sequence for multiple organisms, then the header needs to be formated as following: <br>
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/FASTA2.png" alt="<-----ERROR-----> How to have multiple chromosomal/organism fasta reference file.">
</ul>
</p>
</details>
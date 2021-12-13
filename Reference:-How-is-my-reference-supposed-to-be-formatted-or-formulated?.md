# INPUT
#### Input Reference: GTF
#### This section is dedicated to explaining the reference, GTF.
I will show what type of reference files are accepted and examples of how the GTF files are required to be formatted/formulated

<details>
   <summary>1. GFF/.gff3 format:</summary>
   <p> 
<ul>
<li> Most common gene annotation format is the <a href="https://m.ensembl.org/info/website/upload/gff3.html">GFF3</a> format. While being the most common format, FLAME requires a specific formating of the <a href="https://www.ensembl.org/info/website/upload/gff.html">GTF</a> format.
<li> My recommendation is to download the annotation file for your organism through NCBI
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/GFF.png" alt="<-----ERROR----->How to download the gff3-file for the conversion into GTF file">
</ul>
</p>
</details>

<details>
   <summary>2. Conversion into GTF/.gtf format:</summary>
   <p> 
<ul>
<li> While you could use another open-source or propreitary software when converting the GFF3-file into a GTF-file, the FLAME program is deigned with using the <a href="https://usegalaxy.org/">Galaxy web-based platform</a> in mind. Using the standardized format is planned to be integrated into the FLAME program.
<li> My recommendation is to upload the GFF3 file into Galaxy
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/GalaxyInput.png" alt="<-----ERROR----->How to upload data onto the Galaxy web-based platform">
<li> Following uploading the GFF3 file, using the <code>gffread</code> function, with the important parameters highlighted in red:
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/GalaxyConversion.png" alt="<-----ERROR----->How to convert GFF3 into GTF using the Galaxy web-based platform">
<li> Ideally, your GTF annotation reference file should resemble or be formated like this:
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/GTF.png" alt="<-----ERROR----->How the ideal GTF file for FLAME is formated">
</ul>
</p>
</details>

<details>
   <summary>3. Adding additional exons to your reference:</summary>
   <p>
<ul>
<li> Once you have cycled through FLAME once and have one or several novel exons suggested, to add the novel exons to the GTF annotation reference file, one simply needs to manually add an additional line in the GTF-file with all but the exon starting and ending position being altered. Remember to also specify that the added novel exon is "<code>exon</code>" and not "<code>CDS</code>" in the third column as the CDS are automatically filtered out in the FLAME workflow.
<li> Ideally, your additional exon follows this format, with the novel exons highlighted in red:
<img src="https://github.com/marabouboy/FLAME/blob/main/Assets/GTFNovelExon.png" alt="<-----ERROR----->Example of how additional exons are added to the GTF-file">
</ul>
</p>
</details> 
Note: These functions are included in the `genomes` package (read.ncbi.ftp) or `genomes2`.

There are over 30000 locus tag prefixes registered at
[NCBI](http://www.ncbi.nlm.nih.gov/genomes/lltp.cgi) and almost 150 microbial
species have 20 or more sequenced strains with a different locus tag prefix.
In many cases, it is necessary to identify the strain that is most often
studied in the literature and in Entrez Genomes these are often listed as the Reference genome or community selected.
For example, the [Burkholderia pseudomallei](http://www.ncbi.nlm.nih.gov/genome/476) page
in Entrez Genomes lists the Reference genome as *B. pseudomallei* strain K96243. This strain
may also be identified using the `referenceGenome` function, which searches
Entrez Genome using a species name.  The next step is to download the annotations from the Genomes ftp site (ftp.ncbi.nlm.nih.gov/genomes/Bacteria).  The `read.ncbi.ftp` function 
requires the name of the ftp organism directory (usually a combination of name and project id) 
and reads most types of RefSeq files on the site including GFF3 files below.


	referenceGenome("Burkholderia pseudomallei")
	[1] "Reference genome, Community selected, UniProt : Burkholderia pseudomallei K96243"
	[2] "Project id : 57733"
	
	data(Bacteria)  # list of directories in FTP
	subset(Bacteria, pid ==  57733)
	                                         name mode size       date   pid
	386 Burkholderia_pseudomallei_K96243_uid57733    d 4096 2010-12-06 57733
	
	bpgff <- read.ncbi.ftp( "Burkholderia_pseudomallei_K96243_uid57733", "gff")
	bpgff
	GRanges with 5935 ranges and 4 metadata columns:
	       seqnames       ranges strand |       locus     feature              description        gene
	          <Rle>    <IRanges>  <Rle> | <character> <character>              <character> <character>
	  [1] NC_006350 [   1, 1116]      - |    BPSL0001         CDS carboxylate-amine ligase            
	  [2] NC_006350 [1161, 2375]      - |    BPSL0002         CDS     hypothetical protein  
	  ... 

	table(values(bpgff)$feature)

	    CDS miscRNA  pseudo    rRNA    tRNA 
	   5728       8     126      12      61 
     
The `summaryTag` function lists the locus tag prefixes, suffixes and tag ranges
from coding regions.  The prefixes are needed to search PMC, create
the string pattern to extract locus tags from XML, and expand tag pairs marking the
start and end of a region.  Alternately, the locus
tags or gene names could be used as a dictionary to find matches within the
document, but in many cases there are new locus tags and especially gene
names in the literature that are not found within GFF3 files.

	summaryTag(bpgff)
	$prefix
	BPSL BPSS 
	3399 2329 

	$suffix
	 a  A  b  B  c  d 
	36 42  3  6  1  1 

	$range
	[1]    1 3431

	$digits
	   4 
	5728 

Finally, this checks if the features within the GFF3 file are sorted and then saves the tags and gene names.

	is.sorted(bpgff)
	bplocus <- values(bpgff)$locus
	bpgenes <- sort(unique(unlist( strsplit(values(bpgff)$gene, ",") )))


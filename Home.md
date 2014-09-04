#Overview

The `pmcOAI` function loads Open Access articles from PMC into an `XMLInternalDocument`.  There are a number of helper functions that parse the XML document including
  *`pmcText` splits xml into a list of subsections, where each subsection is a vector of paragraphs or sentences
  *`pmcTable` extracts tables into a list of data frames
  *`pmcSupp` lists supplementary files and optionally downloads them
  *`pmcRef` returns a data frame containing references
  *`pmcMetadata` lists metadata fields


The package was initially described in [BMC Bioinformatics](http://www.biomedcentral.com/1471-2105/15/43/abstract) and that paper focused on extracting locus tags mentioned in full text and tables.  You can use this code to find _Burkholderia pseudomallei_ locus tags mentioned
```R
gff <- read.ncbi.ftp( "Burkholderia_pseudomallei_K96243_uid57733", "gff")
tags <- "(BPSL0* OR BPSL1* OR BPSL2* OR BPSL3* OR BPSS0* OR BPSS1* OR BPSS2*)"
bp <- ncbiPMC(paste(tags, "AND (Burkholderia[TITLE] OR Burkholderia[ABSTRACT]) AND open access[FILTER]")) 
pmcLoop(bp, gff, prefix = "BPS[SL]" , suffix= "[abc]",  file="bp.tab")
```
Check the links for details 

  * [[Download Reference Genomes]]
  * [[Find publications]]
  * [[Parse XML]]
  * [[Using XPath]]
  * [[Find features]]

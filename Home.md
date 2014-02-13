You can use this code to find _Burkholderia pseudomallei_ locus tags mentioned in PMC full text and tables.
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

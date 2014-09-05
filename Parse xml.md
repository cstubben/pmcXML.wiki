The XML version of Open Access articles are downloaded from the [PMC Open Archives Initiative](https://www.ncbi.nlm.nih.gov/pmc/tools/oai/) service using the `pmcOAI` function.  This function removes the namespace for easier XPath queries and adds carets (^) within superscript tags and hyperlinked table footnotes for displaying as plain text (since numeric footnotes are often associated with numeric values or character footnotes are added to ends of locus tags, for example, BPSL0075<sup>a</sup> is displayed as BPSL0075^a and not BPSL0075a since both BPSL0075 and BPSL0075a are valid tag names).  The function also saves a local copy for future use and will use that copy instead of downloading a second time (therefore a directory path should be specified as an option, default is ~/downloads/pmc).  In this example, the reference from [Chieng et al. 2012](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3418162) is loaded into R as an `XMLInternalDocument`. For more details on parsing XML using XPath expressions and the XML package, see [[Using XPath]].  

    id <- "PMC3418162"
    doc <- pmcOAI(id)

The `pmcXML` package includes separate functions to parse full-text, tables
and supplements from the XML document (`pmcText, pmcTable, pmcSupp`).
The `pmcText` function splits the XML document into a list of subsections and also
includes title, abstract, section titles, and captions from figure, table and
supplements.  Each subsection is either a vector of paragraphs or sentences which are split 
using `sentDetect` in `openNLP` or `splitP` in this package (this latter option was kept since sentDetect does not split on sentences ending in numbers like Table 1).  Finally,  the full path to subsection titles are included in the list names.

```R
txt <- pmcText(doc, sentence=FALSE)  #vector of paragraphs
txt <- pmcText(doc, openNLP=TRUE)    # vector sentences split by openNLP  
txt <- pmcTxt(doc)   ## default
length(txt)  # list with title, abstract, 20 subsections,  3 captions and section titles
[1] 26
## Number of sentences
sapply(txt, length)
                                                                 Main title 
                                                                          1 
                                                                   Abstract 
                                                                          8 
                                                                 Background 
                                                                         21 
                       Results; Infection model and bacterial RNA isolation 
                                                                         18 
                                Results; The global gene expression profile 
                                                                         18 
                        Results; Intracellular metabolism and ion transport 
                                                                         13 
          Results; Expression of virulence and virulence-associated factors 
                                                                          9 
                                            Results; Stress responses genes 
                                                                          7 
                 Results; DNA topology and growth arrest within macrophages 
                                                                         12 
                                                                 Discussion 
                                                                         52 
                                                                Conclusions 
                                                                          3 
                            Methods; Bacterial strain and growth conditions 
                                                                          2 
                                                                        ...
# first two elements of list
txt[1:2]
$`Main title`
[1] "Burkholderia pseudomallei transcriptional adaptation in macrophages."

$Abstract
[1] "Burkholderia pseudomallei is a facultative intracellular pathogen of phagocytic and non-phagocytic cells."                                                                                       
[2] "How the bacterium interacts with host macrophage cells is still not well understood and is critical to appreciate the strategies used by this bacterium to survive and how intracellular survival leads to disease manifestation." 
[3] "Here we report the expression profile of intracellular B. pseudomallei following infection of human macrophage-like U937 cells."  
[4] "During intracellular growth over the 6 h infection period, approximately 22 % of the B. pseudomallei genome showed significant transcriptional adaptation."
...
```

The resulting list can be easily converted to a Corpus and further analyzed using the text-mining package.

	package(tm)
	Corpus(VectorSource(txt))

The list can also be searched directly using the `grep` function.  Since these
types of searches are common, we created a wrapper called `searchPMC` that
returns the results as a single table.  The `findTags`, `findGenes` and other
functions described in the next section also use `searchPMC` to find matches.

```R
lapply(txt, function(y) grep( "BPS[SL]", y, value=TRUE) )
searchPMC(txt, "BPS[SL]")
                                                            section
1               Results; Intracellular metabolism and ion transport
2               Results; Intracellular metabolism and ion transport
3               Results; Intracellular metabolism and ion transport
4 Results; Expression of virulence and virulence-associated factors
5 Results; Expression of virulence and virulence-associated factors
                                                                                                                                                                                                                                                                                                                            mention
1                                                                                                        Anaerobic metabolism pathway genes such as BPSS1279 (threonine dehydratase), BPSL1771 (cobalamin biosynthesis protein CbiG) and BPSS0842 (benzoylformate decarboxylase) were up-regulated throughout the infection period.
2                    Nevertheless, none of the components of the anaerobic respiratory chain showed significant changes in expression except for BPSL2311 (putative respiratory nitrate reductase delta chain) and BPSL2312 (putative respiratory nitrate reductase gamma chain) that were induced at the early stage of infection.
3                                                                                                              The major nitrogen source in the intracellular compartment is most likely methylamine and purine as suggested by the increased expression of methylamine utilization protein (BPSS0404) and allantoicase (BPSL2945).
4 These include the main capsular polysaccharide biosynthesis (BPSL2787-BPSL2810) genes, two potential surface polysaccharide biosynthesis gene clusters (BPSS0417-BPSS0429 and BPSS1825-BPSS1834), majority of genes in the lipopolysaccharide (LPS) biosynthesis cluster and genes encoding for flagella assembly and chemotaxis.
5                                                                                                                                                        One of the six clusters of the type VI secretion system, the tss-5 cluster (BPSS1493-BPSS1511), was up-regulated up to 182-fold during intracellular infection (Figure 8).
```	 

The `pmcTable` function parses the XML tables into a list of data.frames.
This functions uses rowspan and colspan attributes within the th and td tags
to correctly format and repeat cell values as needed.  For example, [Table
1](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3418162/table/T1) includes a
multi-line header spanning four columns which is repeated across each cell
and then the two rows are combined into a single header row for display.
The caption and footnotes for each table are also saved as attributes.

	x2 <- pmcTable(doc)
	[1] "Parsing Table 1 Twenty-five common up-regulated genes of B. pseudomallei during intracellular growth in host macrophages relative to in vitro growth"
	[1] "Parsing Table 2 Gene function enrichment analysis of B. pseudomallei common up-regulated and down-regulated genes throughout growth within host macrophages"
	[1] "Parsing Table 3 List of oligonucleotides used in real-time qPCR experiments"

	x2[[1]][1:4, 1:4]
	      Gene                            Description Fold Change (in vivo/in vitro) at the indicated time (h): 1 Fold Change (in vivo/in vitro) at the indicated time (h): 2
	1 BPSL0184 Putative rod shape-determining protein                                                       23.83                                                       15.31
	2 BPSL0842           Benzoylformate decarboxylase                                                       70.27                                                       31.78
	3 BPSL0886                   Hypothetical protein                                                       12.29                                                        8.36
	4 BPSL1067                   Hypothetical protein                                                        8.39                                                        5.15

	attributes(x2[[1]])
	$id
	[1] "PMC3418162"
	$file
	[1] "http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3418162/table/T1"
	$label
	[1] "Table 1"
	$caption
	[1] "Twenty-five common up-regulated genes of B. pseudomallei during intracellular growth in host macrophages relative to in vitro growth"
	$footnotes
	[1] "Note: * Genes selected for real-time qPCR analysis."


Subheadings are common in many tables like [Table
2](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3418162/table/T2) and since
we often need to display a single row only, these subheadings are repeated down
the rows using `repeatSub`.  In addition, we can collapse the row into a single
delimited string containing column names and row values using `collapse2`.
The `searchPMC` function may also be used to search the tables and returns
the table name and matching rows in collapsed format.

	t2 <- repeatSub(x2[[2]])
	t2
	             subheading                 Functional class or pathway No. of genes regulated No. of genes in genome Significance (p-value)
	1    Up-regulated genes      Benzoate degradation via hydroxylation                      3                     29           3.33 × 10^-2
	2  Down-regulated genes Amino sugar and nucleotide sugar metabolism                     22                     39          7.98 × 10^-10
	3  Down-regulated genes                        Bacterial chemotaxis                     23                     46           2.65 × 10^-9

	collapse2(t2)[1:3]
	[1] "Row 1 of 11; subheading=Up-regulated genes;Functional class or pathway=Benzoate degradation via hydroxylation;No. of genes regulated=3;No. of genes in genome=29;Significance (p-value)=3.33 × 10^-2"         
	[2] "Row 2 of 11; subheading=Down-regulated genes;Functional class or pathway=Amino sugar and nucleotide sugar metabolism;No. of genes regulated=22;No. of genes in genome=39;Significance (p-value)=7.98 × 10^-10"
	[3] "Row 3 of 11; subheading=Down-regulated genes;Functional class or pathway=Bacterial chemotaxis;No. of genes regulated=23;No. of genes in genome=46;Significance (p-value)=2.65 × 10^-9" 
	

The `pmcSupp` function parses the list of supplementary files into a
data.frame.  The XML file only includes the links to supplements and
therefore a file name or row number from the returned list is needed to load the file into R.
This function reads files in a variety of formats including Excel, Word,
HTML, PDF, text and compressed files are automatically unzipped using the unix
`unzip` command.  Excel files are read using the `read.xls` function in the
[gdata](http://cran.r-project.org/web/packages/gdata/index.html) package.
We added some extra code to the perl function `xls2csv.pl` within `gdata`
to add carets before superscripts (again, in many cases numeric footnotes
are associated with numeric values or character footnotes are added to ends
of locus tags).  Microsoft Word documents are converted to html files using
the Universal Office Converter `unoconv` and then tables within the html
files are read using `readHTMLtable` in the XML package.  The tables within
HTML files are also loaded using `readHTMLtable`.  PDF files are converted to
text using the unix script `pdftotext` and the resulting file is read into R
using `readLines`.  Most of these files require some manual post-processing,
for example, fixing the multi-line header missed by `read.xls` below.

	pmcSupp(doc)
	              label                                                                                                                                  caption                    file  type
	1 Additional file 1 List of 1259 common down-regulated genes of B. pseudomallei during intracellular growth in host macrophages relative to in vitro growth. 1471-2164-13-328-S1.xls excel

	# s1 <- pmcSupp(doc, "1471-2164-13-328-S1.xls") OR
	s1 <- pmcSupp(doc, 1)
	nrow(s1)
	[1] 1260
	head(s1)
	      Gene                               Description Fold change (in vivo/in vitro) at the indicated time (h)                   
	1                                                                                                         1.00  2.00  4.00  6.00
	2 BPSL0001                      Hypothetical protein                                                     -4.68 -2.81 -5.56 -3.47
	3 BPSL0004        hupA, DNA-binding protein HU-alpha                                                    -10.39 -7.77 -9.82 -3.07
	4 BPSL0005 Putative cobalamin synthesis protein/P47K                                                     -5.69 -3.97 -5.77 -2.98
	5 BPSL0006                      Hypothetical protein                                                     -6.42 -3.98 -7.50 -6.94
	6 BPSL0008 gspE, general secretory pathway protein E                                                     -6.42 -3.00 -4.74 -4.79

The `pmcRef` functions returns the 61 references cited as a data.frame

```R
ref <- pmcRef(doc)
nrow(ref)
[1] 61
head(ref)
      pmid                                                    authors year                                                                                                                               title                  journal volume     pages label id    type
1 12767750                                                   White NJ 2003                                                                                                                         Melioidosis                   Lancet    361 1715-1722    NA B1 journal
2 10674650                                         Brett PJ, Woods DE 2000                                                                                         Pathogenesis of and immunity to melioidosis                Acta Trop     74   201-210    NA B2 journal
3     <NA>                                        Cheng AC, Currie BJ 2005                                                                          Melioidosis: epidemiology, pathophysiology, and management        ClinMicrobiol Rev     18   383-416    NA B3 journal
4 10975006                 Currie BJ, Fisher DA, Anstey NM, Jacups SP 2000                                                                   Melioidosis: acute and chronic disease, relapse and re-activation Trans R Soc Trop Med Hyg     94   301-304    NA B4 journal
5 11165114                     Jenney AW, Lum G, Fisher DA, Currie BJ 2001 Antibiotic susceptibility of Burkholderia pseudomallei from tropical northern Australia and implications for therapy of melioidosis  Int J Antimicrob Agents     17   109-113    NA B5 journal
6 16541135 Wiersinga WJ, van der Poll T, White NJ, Day NP, Peacock SJ 2006                                                           Melioidosis: insights into the pathogenicity of Burkholderia pseudomallei        Nat Rev Microbiol      4   272-282    NA B6 journal
```

The `pmcMetadata` function parses various metadata fields from the XML document and also retrieves MeSH terms from PubMed.

```R
meta<-pmcMetadata(doc)
R> meta
$id
[1] "22823543"

$title
[1] "Burkholderia pseudomallei transcriptional adaptation in macrophages"

$author_display
[1] "Sylvia Chieng, Laura Carreto, Sheila Nathan"

$journal_display
[1] "2012 BMC Genomics 13:328"

$year
[1] "2012"

$published_online
[1] "2012 July 23"

$first_author
[1] "Chieng"

$journal
[1] "BMC Genomics"

$publisher
[1] "BioMed Central"

$pmid
[1] "22823543"

$pmcid
[1] "PMC3418162"

$doi
[1] "10.1186/1471-2164-13-328"

$URL
[1] "http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3418162"

$author
[1] "Sylvia Chieng" "Laura Carreto" "Sheila Nathan"

$affiliation
[1] "School of Biosciences and Biotechnology, Faculty of Science and Technology, Universiti Kebangsaan Malaysia, Bangi, 43600, Malaysia" "CESAM and Departamento de Biologia, Universidade de Aveiro, Campus de Santiago, Aveiro, 3810-193, Portugal"                        

$Keywords
[1] "Burkholderia pseudomallei" "Macrophage"                "Transcriptome analysis"   

$subject
[1] "Research Article"

$MeSH
 [1] "Adaptation, Physiological"                          "Bacterial Proteins/genetics"                        "Bacterial Proteins/metabolism"                      "Burkholderia pseudomallei/genetics"                 "Burkholderia pseudomallei/growth &amp; development" "Burkholderia pseudomallei/metabolism"               "Down-Regulation"                                   
 [8] "Gene Expression Profiling"                          "Humans"                                             "Macrophages/metabolism"                             "Macrophages/microbiology"                           "Oligonucleotide Array Sequence Analysis"            "RNA, Bacterial/metabolism"                          "Sigma Factor/genetics"                             
[15] "Sigma Factor/metabolism"                            "Time Factors"                                       "Transcriptome"                                      "U937 Cells"                                         "Up-Regulation"  
```

Finally, we typically combine the results from the five functions above into a single list and use `listToSolr` to write the contents a Solr XML file for indexing.
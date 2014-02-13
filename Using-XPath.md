This section describes some internal XML parsing details using the [XML package](http://cran.r-project.org/web/packages/XML/index.html).   The `pmcOAI` function uses `xmlParse` to generate the XML tree within the R session, so objects are stored as an `XMLInternalDocument` class and can be queried using XPath expressions below. 

    id <- "PMC3418162"
    doc <- pmcOAI(id)

This query list all 87 tags and counts the number of occurrences (only first 16 displayed).

    table( xpathSApply(doc, "//*", xmlName)) 
               abstract                    aff                article     article-categories 
                      1                      2                      1                      1 
             article-id           article-meta          article-title                   back 
                      4                      1                     62                      1 
                   body                   bold                caption                    col 
                      1                     40                     13                     13 
               colgroup                contrib          contrib-group       copyright-holder 
                      3                      3                      1                      1 
  
You can search down the XML tree and find the three main nodes of a PMC XML file.  These include the front with abstract, body with main text, and back with references.

    xpathSApply(doc, "//article/child::node()", xmlName)
    # OR xpathSApply(doc, "//article/*", xmlName)
    [1] "front" "body"  "back"

In some cases, tag names are not specific, so searching up the tree may help find a specific type of tag.  For example, article-titles are included within the references or main title and therefore both tags are needed to return the main title.

    table( xpathSApply(doc, "//article-title/parent::node()", xmlName) )
    # OR table( xpathSApply(doc, "//article-title/..", xmlName) )
    mixed-citation    title-group 
                61              1 
    xpathSApply(doc, "//title-group/article-title", xmlValue)
    [1] "Burkholderia pseudomallei transcriptional adaptation in macrophages"

Captions may also be associated with figures, tables and supplements, so listing only table captions requires adding the table-wrap node before the caption.

    table( xpathSApply(doc, "//caption/parent::node()", xmlName) )
      fig                  media supplementary-material             table-wrap 
        8                      1                      1                      3 

    xpathSApply(doc, "//table-wrap/caption", xmlValue)
    [1] "Twenty-five common up-regulated genes of B. pseudomallei during intracellular growth in host macrophages relative to in vitro growth"         
    [2] "Gene function enrichment analysis of B. pseudomallei common up-regulated and down-regulated genes throughout growth within host macrophages"
    [3] "List of oligonucleotides used in real-time qPCR experiments" 

The first function below will list all 27 section titles and the second functions lists only the 8 main sections in the document (not subsections). 

    xpathSApply(doc, "//sec/title", xmlValue)
     [1] "Background"                                               "Results"                                                 
     [3] "Conclusions"                                              "Background"                                              
     [5] "Results"                                                  "Infection model and bacterial RNA isolation"             
     [7] "The global gene expression profile"                       "Intracellular metabolism and ion transport"              
     [9] "Expression of virulence and virulence-associated factors" "Stress responses genes"                                  
    [11] "DNA topology and growth arrest within macrophages"        "Discussion"                                              
   
    xpathSApply(doc, "//body/sec/title", xmlValue)
    [1] "Background"             "Results"                "Discussion"             "Conclusions"            "Methods"                "Competing interests"   
    [7] "Authors’ contributions" "Supplementary Material"

The `pmcText` function currently uses the second XPath query to split the document into main sections using `getNodeSet` and then loops through each section to split the full text into complete sentences.

    x <-getNodeSet(doc, "//body/sec")

In many cases, we would like to find features associated with subsections like "Expression of virulence factors" above.  Our current solution is to use `xmlAncestors` to count the number of section title parents, thus allowing us to get a vector of subsection names and their indentation level in the tree/hierarchy.  We use the `path.string` function to write the entire path string, so subsections at any depth will contain a delimited list of all parent titles.  Finally, we loop through these new subsections and save a list of full text sentences.  As always, we welcome any comments or suggestions on improving the code.

    doc2 <- xmlDoc(x[[2]])  
    y <- xpathSApply(doc2, "//sec/title", xmlValue)
    n <- xpathSApply(doc2, "//sec/title", function(y) length(xmlAncestors(y) ))
    n
    [1] 2 3 3 3 3 3 3
    path <- path.string(y, n)
    path
    [1] "Results"                                                           "Results; Infection model and bacterial RNA isolation"             
    [3] "Results; The global gene expression profile"                       "Results; Intracellular metabolism and ion transport"              
    [5] "Results; Expression of virulence and virulence-associated factors" "Results; Stress responses genes"                                  
    [7] "Results; DNA topology and growth arrest within macrophages"       






**[Kyoto Encyclopedia of Genes and Genomes](https://www.genome.jp/kegg/)**

***

## Database Overview --- Types & Content
KEGG is a manually curated knowledge resource for understanding high-level functions and utilities of biological systems such as the cell, the organism, and the ecosystem, from the perspective of genomic and molecular-level information. This resource enables researchers to conduct systematic analysis of gene functions, linking genomic information with higher-order functional information.

Data stored in KEGG spans four areas: molecular building blocks of genes and proteins (**_genomic_**); chemical substances that are integrated with the knowledge on molecular interactions (**_chemical_**); relation networks (**_systemic_**); and disease and drug information as perturbations to the biological system (_**health**_).\
![KEGG Overview](https://www.genome.jp/kegg/docs/fig/kegg_overview.png)

KEGG consists of 18 integrated databases. They are broadly categorized into the four types of data described above, distinguished by color-coded web pages.

![KEGG.png](https://oup.silverchair-cdn.com/oup/backfile/Content_public/Journal/nar/49/D1/10.1093_nar_gkaa970/1/m_gkaa970fig1.jpeg?Expires=1648605397&Signature=FTCmaMnp75yHhvbYcvlSVbksv7sHDpcWJAalHWS-ABNfy72uOny6kz~oUkbvmALs70iHofDtzoP-qfndALfUJ0eyrD-bnO8h7~ipoxATijViSUMubtQgpL~etA7sgCrTy2WvuuumhPU-3hnbBVZmo8zpqUrs8Mq5GspfYBccAMARaHAkXok9sg17QrEr2SM7rzVrHxDgvFtyIxbBenzYuUrV2RYDW1FY1SK1ySn19whvqTKEXHKX~0NaDvLI0pvSOoHRVaaAftPjYrbwxk8CbSYfxt7bqPSEu3DNYGAIrpRttNOmlFZ8MREuE~O9p67LlJrcXYGbeB0QMyUg1cBtAg__&Key-Pair-Id=APKAIE5G5CRDK6RD3PGA)

#### Key Databases
* **GENES database:** collection of gene catalogs for all the completely sequenced genomes and some partial genomes with up-to-date annotation of gene functions.
* **PATHWAY databases:** graphical representation of cellular processes such as membrane transport, signal transduction, and cell cycle. This database is supplemented by a set of ortholog group tables for information about conserved subpathways (_pathway motifs_), which are often encoded by positionally coupled genes on the chromosome --- they are especially handy in predicting gene functions.
* **LIGAND Database:** information on chemical compounds, enzyme molecules, and enzymatic reactions.

  The KEGG databases are daily updated and made freely available

## Release & Updates 
* Development of the KEGG database was initiated in 1995 under the Japanese Human Genome Project. It is managed and maintained by [Kanehisa Laboratories](https://www.kanehisa.jp/).

* The KEGG databases are updated **daily** and made freely available at the [KEGG Website](https://www.genome.jp/kegg/). The updated content is mirrored to the [GenomeNet website](https://www.genome.jp/kegg/) one day later. A fixed version is released every three months labeled by release number.

## Format & Location
* In addition to **search fields** on each KEGG database web page, the resource also provides Java graphics tools for browsing genome maps, comparing two genome maps, and manipulating expression maps, as well as computational tools for sequence comparison, graph comparison, and path computation.

* KEGG is available as [KEGGREST](https://bioconductor.org/packages/release/bioc/html/KEGGREST.html), an **R package** that provides a client interface to the Kyoto Encyclopedia of Genes and Genomes REST server. 

## Associated Identifiers
* Each biological object represented in KEGG usually takes the form of a prefix followed by a five-digit number.
> For example, _hsa05010_ stands for the pathway map of Alzheimer's disease in the PATHWAY database; _K04505_ stands for the functional ortholog of presenilin 1 in the ORTHOLOGY database.
> For GENES, SSDB, ENZYME, and VARIANT databases, the identifier resembles the form "db:entry". Such as _hsa:5663_ for human presenilin 1 (PSEN1) in the GENES database and _hsa_var:5663v1_ for its mutation in the VARIANT database. 

* One important principle of organizing biological objects in the KEGG database is the distinction of reference data (**classes**) and variation data (**instances**). **For example, K04505 is a class of presenilin 1 and hsa:5663 is an instance in humans**. 

* The **NETWORK** database is a human-specific database consisting of network elements, defined as functionally meaningful segments of signaling and other pathways and identified by **"N numbers"**. There are three types of networks: reference networks, disease-related variant (perturbed) networks, and drug-target relations. 

### References
1. Kanehisa, M. and Goto, S.; KEGG: Kyoto Encyclopedia of Genes and Genomes. Nucleic Acids Res. 28, 27-30 (2000).[[DOI]](https://academic.oup.com/nar/article/28/1/27/2384332)
2. Kanehisa, M; Toward understanding the origin and evolution of cellular organisms. Protein Sci. 28, 1947-1951 (2019) [[DOI]](https://onlinelibrary.wiley.com/doi/10.1002/pro.3715)
3. Kanehisa, M., Furumichi, M., Sato, Y., Ishiguro-Watanabe, M., and Tanabe, M.; KEGG: integrating viruses and cellular organisms. Nucleic Acids Res. 49, D545-D551 (2021). [[DOI]](https://academic.oup.com/nar/article/49/D1/D545/5943834?login=true)
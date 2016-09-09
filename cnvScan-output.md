# cnvScan output file format

Format of the cnvScan output file

| ColumnID | Column name | Description |
|:---------|:------------|:------------|
| 1 | chr | Chromosome |
| 2 | start | Start genomic location  |
| 3 | end | End genomic location |
| 4 | cnv_state | Deletion (1) / Duplication (3) |
| 5 | score | Default CNV prediction score |
| 6 | len | Length of the CNV (in bp) |
| 7 | inDB_count | In-house database CNV count |
| 8 | inDB_MinMaxMedian | Minimum, Maximum and Median database score (CNVQ) |
| 9 | gene_name | List of genes internal to the CNV. Genes completely internal to CNV are indicated with :F and Genes partially covered are indicated with :P |
| 10 | gene_type | [Gene type in GENCODE](http://www.gencodegenes.org/gencode_biotypes.html) |
| 11 | gene_id | Ensenble GeneID |
| 12 | exon_count | Number of exons of genes partially covered by CNV |
| 13 | UTR | UTRs of genes partially covered by CNV  |
| 14 | transcript | Transcripts of genes partially covered by CNV |
| 15 | phastConElement_count | PhastCon element count |
| 16 | phastConElement_minMax | Minimum and Maximum PhastCon element scores |
| 17 | haplo_insufIdx_count | Haploinsufficiency count |
| 18 | haplo_insufIdx_score | Haploinsufficiency score |
| 19 | Gene_intolarance_score | Gene intolerance score |
| 20 | sanger_cnv | Sanger CNV count |
| 21 | dgv_cnv | DGV CNV count |
| 22 | dgv_varType | [DGV Type] (http://dgv.tcag.ca/dgv/app/faq?ref=)  |
| 23 | dgv_varSubType | [DGV SubType] (http://dgv.tcag.ca/dgv/app/faq?ref=) |
| 24 | dgv_pubmedId | DGV PubMedID |
| 25 | DGV_Stringency2_count | [Inclusive map CNV count] (http://www.ncbi.nlm.nih.gov/pubmed/25645873) |
| 26 | DGV_Stringency2_PopFreq |  |
| 27 | DGV_Stringency12_count | [Stringency map CNV count] (http://www.ncbi.nlm.nih.gov/pubmed/25645873) |
| 28 | DGV_Stringency12_popFreq |  |
| 29 | 1000g_del | 1000 genome deletion count |
| 30 | 1000g_ins | 1000 genome duplication count |
| 31 | omim_morbidMap | OMIM gene |
| 32 | ddd_mutConsequence | DECIPHER development disorder consequence |
| 33 | ddd_diseaseName | DECIPHER development disorder |
| 34 | ddd_pubmedId | DECIPHER development disorder PubMedID |
| 35 | clinVar_disease | ClinVar CNV count |
| 36 | hgvs_varName | HGVS name of the CNV if reported in ClinVar |

## gene list

If a gene list is used when invoking cnvScan_VarFilt, three additional fields are inherited from the gene list and appended to the output file

| ColumnID | Column name | Description |
|:---------|:------------|:------------|
| 1 | PIDD_GENE | PIDD_GENE |
| 2 | Inheritance | Inheritance (AD, AR, XD, XR, etc)  |
| 3 | Phenotype | Long Phenotype description |
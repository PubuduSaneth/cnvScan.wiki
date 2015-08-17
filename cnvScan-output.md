# cnvScan output file format

| ColumnID | Column name | Description | Eg |
|:---------|:------------|:------------|:---|
| 1 | chr | Chromosome |  |
| 2 | start | Start genomic location  |  |
| 3 | end | End genomic location |  |
| 4 | cnv_state | Deletion / Duplication | 1 or 3 |
| 5 | score | Default CNV prediction score |  |
| 6 | len | Length of the CNV (in bp) |  |
| 7 | inDB_MinMaxMedian | Minimum, Maximum and Median database score (CNVQ) |  |
| 8 | gene_name | List of genes internal to the CNV. Genes completely internal to CNV are indicated with :F and Genes partially covered are indicated with :P |  |
| 9 | gene_type | [Gene type in GENCODE](http://www.gencodegenes.org/gencode_biotypes.html) |  |
| 10 | gene_id | Ensenble GeneID |  |
| 11 | exon_count | Number of exons of genes partially covered by CNV |  |
| 12 | UTR | UTRs of genes partially covered by CNV  |  |
| 13 | transcript | Transcripts of genes partially covered by CNV |  |
| 14 | phastConElement_count | PhastCon element count |  |
| 15 | phastConElement_minMax | Minimum and Maximum PhastCon element scores |  |
| 16 | haplo_insufIdx_count | Haploinsufficiency count |  |
| 17 | haplo_insufIdx_score | Haploinsufficiency score |  |
| 18 | Gene_intolarance_score | Gene intolerance score |  |
| 19 | sanger_cnv | Sanger CNV count |  |
| 20 | dgv_cnv | DGV CNV count |  |
| 21 | dgv_varType | [DGV Type] (http://dgv.tcag.ca/dgv/app/faq?ref=)  |  |
| 22 | dgv_varSubType | [DGV SubType] (http://dgv.tcag.ca/dgv/app/faq?ref=) |  |
| 23 | dgv_pubmedId | DGV PubMedID |  |
| 24 | DGV_Stringency2_count | [Inclusive map CNV count] (http://www.ncbi.nlm.nih.gov/pubmed/25645873) |  |
| 25 | DGV_Stringency2_PopFreq |  |  |
| 26 | DGV_Stringency12_count | [Stringency map CNV count] (http://www.ncbi.nlm.nih.gov/pubmed/25645873) |  |
| 27 | DGV_Stringency12_popFreq |  |  |
| 28 | 1000g_del | 1000 genome deletion count |  |
| 29 | 1000g_ins | 1000 genome duplication count |  |
| 30 | omim_morbidMap | OMIM gene |  |
| 31 | ddd_mutConsequence | DECIPHER development disorder consequence |  |
| 32 | ddd_diseaseName | DECIPHER development disorder |  |
| 33 | ddd_pubmedId | DECIPHER development disorder PubMedID |  |
| 34 | clinVar_disease | ClinVar CNV count |  |
| 35 | hgvs_varName | HGVS name of the CNV if reported in ClinVar |  |


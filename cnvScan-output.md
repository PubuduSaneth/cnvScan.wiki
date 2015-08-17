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
| 10 | gene_id |  |  |
| 11 | exon_count |  |  |
| 12 | UTR |  |  |
| 13 | transcript |  |  |
| 14 | phastConElement_count |  |  |
| 15 | phastConElement_minMax |  |  |
| 16 | haplo_insufIdx_count |  |  |
| 17 | haplo_insufIdx_score |  |  |
| 18 | Gene_intolarance_score |  |  |
| 19 | sanger_cnv |  |  |
| 20 | dgv_cnv |  |  |
| 21 | dgv_varType |  |  |
| 22 | dgv_varSubType |  |  |
| 23 | dgv_pubmedId |  |  |
| 24 | DGV_Stringency2_count |  |  |
| 25 | DGV_Stringency2_PopFreq |  |  |
| 26 | DGV_Stringency12_count |  |  |
| 27 | DGV_Stringency12_popFreq |  |  |
| 28 | 1000g_del |  |  |
| 29 | 1000g_ins |  |  |
| 30 | omim_morbidMap |  |  |
| 31 | ddd_mutConsequence |  |  |
| 32 | ddd_diseaseName |  |  |
| 33 | ddd_pubmedId |  |  |
| 34 | clinVar_disease |  |  |
| 35 | hgvs_varName |  |  |


# Source data used for cnvScan annotation

cnvScan use several source datasets to annotate CNVs. The annotation provided by cnvScan is grouped into three categories.

1. Functionally significant information
1. Known CNVs
1. Clinically relevant information

### Functionally significant information

| Source   | Information   | |
|:----------|:---------------|:------|
| [GENCODE](https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#1-gencode-data)  |  HGNC Gene name |  |
|  |    Gene type   |    |
|  | GeneID (Ensemble) |  |
|  | TranscriptID (Ensemble) |   |
|  | Exon count internal to CNV |  |
|  | UTR internal to CNV | [Link](http://www.gencodegenes.org/)    |
|  |  |  |
| PhastCon | PhastCon element count | |
|  | PhastCon element Scores (Minimum and Maximum) | [Link](http://hgdownload.soe.ucsc.edu/goldenPath/hg19/database/)  |
|  |  |  |
| Haploinsufficiency index | Haploinsufficiency score | [Link] (http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001154) |
|  |  |  |
| Gene intolerance | Gene intolerance score | [Link] (http://chgv.org/GenicIntolerance/) |

### Known CNVs

| Source   | Information   | |
|:----------|:---------------|:------|
| Sanger high resolution CNVs | Sanger CNV count | [Link] (https://www.sanger.ac.uk/research/areas/humangenetics/cnv/highres_discovery.html) |
|  |  |  |
| DGV | DGV CNV count |  |
|  | Variant type |  |
|  | Variant subtype |  |
|  | Pubmed ID | [Link] (http://dgv.tcag.ca/dgv/app/home) |
|  |  |  |
| Curated high quality DGV | CNVs from 2 stringency levels |  |
|  | CNV population frequencies | [Link](http://www.ncbi.nlm.nih.gov/pubmed/25645873) |
|  |  |  |
| 1000 Genomes CNVs | Deletions & Insertions | [Link] (http://www.1000genomes.org/announcements/mapping-copy-number-variation-population-scale-genome-sequencing-2011-02-03) |

## Clinically relevant information

| Source   | Information   | |
|:----------|:---------------|:------|
| OMIM morbid map | OMIM disease |  |
|  |  |  |
|  | Pubmed ID | [Link](http://www.omim.org) |
|  |  |  |
| DECIPHER | DECIPHER development disorder genes | [Link](https://decipher.sanger.ac.uk/ddd#ddgenes) |
|  |  |  |
| ClinVar | ClinVar disease |  |
|  | HGVS name of the variant | [Link](http://www.ncbi.nlm.nih.gov/clinvar/) |

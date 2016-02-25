# Source data used for cnvScan annotation

cnvScan use several source datasets to annotate CNVs. The annotation provided by cnvScan is grouped into three categories.

1. Functionally significant information
1. Known CNVs
1. Clinically relevant information

All the source datasets used in the annotation process are available via our [google drive folder] (https://drive.google.com/folderview?id=0Bzdq1mHGGBesfi1zcWlrWU1aTHhaNnN2X0ZETEc0WTBSdlRkRTZVQ2l1cExDd1VnUUdSNEE&usp=sharing)  (resources.tar.gz)

Please follow the rest of the document if you wish to generate datasets from original source files.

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
| [PhastCon] (https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#2-phastcon) | PhastCon element count | |
|  | PhastCon element Scores (Minimum and Maximum) | [Link](http://hgdownload.soe.ucsc.edu/goldenPath/hg19/database/)  |
|  |  |  |
| [Haploinsufficiency index] (https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#3-haploinsufficiency-index) | Haploinsufficiency score | [Link] (http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001154) |
|  |  |  |
| [Gene intolerance] (https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#4-gene-intolerance) | Gene intolerance score | [Link] (http://chgv.org/GenicIntolerance/) |

### Known CNVs

| Source   | Information   | |
|:----------|:---------------|:------|
| [Sanger high resolution CNVs] (https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#5-sanger-high-resolution-cnvs) | Sanger CNV count | [Link] (https://www.sanger.ac.uk/research/areas/humangenetics/cnv/highres_discovery.html) |
|  |  |  |
| [DGV: Database of Genomic Variants](https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#6-dgv) | DGV CNV count |  |
|  | Variant type |  |
|  | Variant subtype |  |
|  | Pubmed ID | [Link] (http://dgv.tcag.ca/dgv/app/home) |
|  |  |  |
| [Curated high quality DGV] (https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#7-curated-high-quality-dgv) | CNVs from 2 stringency levels |  |
|  | CNV population frequencies | [Link](http://www.ncbi.nlm.nih.gov/pubmed/25645873) |
|  |  |  |
| [1000 Genomes CNVs](https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#8-1000-genomes-cnvs) | Deletions & Insertions | [Link] (http://www.1000genomes.org/announcements/mapping-copy-number-variation-population-scale-genome-sequencing-2011-02-03) |

## Clinically relevant information

| Source   | Information   | |
|:----------|:---------------|:------|
| [OMIM morbid map](https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#9-omim-morbid-map) | OMIM disease |  |
|  |  |  |
|  | Pubmed ID | [Link](http://www.omim.org) |
|  |  |  |
| [DECIPHER] (https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#10-decipher) | DECIPHER development disorder genes | [Link](https://decipher.sanger.ac.uk/ddd#ddgenes) |
|  |  |  |
| [ClinVar](https://github.com/PubuduSanet/cnvScan/wiki/Source-data---How-to#11-clinvar) | ClinVar disease |  |
|  | HGVS name of the variant | [Link](http://www.ncbi.nlm.nih.gov/clinvar/) |

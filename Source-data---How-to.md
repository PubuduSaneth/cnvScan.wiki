# How to generate source data
This page describes how to generate source datasets used in cnvScan

***

### 1. GENCODE data

1. Download the GENCODE version you will you in your annotation process from [http://www.gencodegenes.org/releases/current.html](GENCODE current release)
1. Extract HAVANA annotations
 11. `gunzip -c gencode.v19.annotation.gtf.gz | awk '{if($2 == "HAVANA") print $0}' >  havana_gencode.v19.annotation.gtf`
1. Extract ENSEMBL annotations
 11. `gunzip -c gencode.v19.annotation.gtf.gz | awk '{if($2 == "ENSEMBL") print $0}' >  ensembl_gencode.v19.annotation.gtf`
1. Extract header section
 11. `gunzip -c gencode.v19.annotation.gtf.gz | grep -P "^##" > header`
1. Identify Ensemble records which are not annotated in HAVANA project
 11. `intersectBed -a ensembl_gencode.v19.annotation.gtf -b havana_gencode.v19.annotation.gtf -v > notInHanana_gencode.v19.annotation.gtf`
1. Sort and combine to generate HAVANA or ENSEMBL GENCODE dataset
 11. `cat  havana_gencode.v19.annotation.gtf notInHanana_gencode.v19.annotation.gtf | awk 'BEGIN{OFS="\t"}{if($1 !~ /X|Y|M/) {print substr($1,4), $0}}' | sort -k1,1n -k4,4n -k5,5n | cut -d $'\t' -f2- > auto_h_or_e_gencode.v19.annotation.gtf`
 11. `cat  havana_gencode.v19.annotation.gtf notInHanana_gencode.v19.annotation.gtf | awk 'BEGIN{OFS="\t"}{if($1 ~ /X|Y|M/) {print substr($1,4), $0}}' | sort -k1,1 -k4,4n -k5,5n | cut -d $'\t' -f2- > sex_h_or_e_gencode.v19.annotation.gtf`
 11. `cat header auto_h_or_e_gencode.v19.annotation.gtf sex_h_or_e_gencode.v19.annotation.gtf > havana_or_ensembl_gencode.v19.annotation.gtf`

### 2. PhastCon
1. Download PhastConsElements (Eg. phastConsElements100way.txt.gz) file from [UCSC download](http://hgdownload.cse.ucsc.edu/goldenpath/hg19/database/) 
1. Extract necessary information and generate bed file (Chrom, ChromStart, ChromEnd, name, score)
 11`gunzip -c phastConsElements100way.txt.gz  | cut -f2,3,4,5,6 > phastConsElements100wayFormatted.bed.gz`
 11. Index the bed file using tabix (http://www.htslib.org/doc/tabix.html) (http://bioinformatics.oxfordjournals.org/content/27/5/718.full)

### 3. Haploinsufficiency index

1. Download Dataset_S2.txt (Supplementary Information ) from [http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001154](http://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001154)
2. Extract necessary information and generate the bed file 
 11. `awk 'BEGIN{OFS="\t"}{if($1 ~ /chr/){split($4,a,"|"); print $1,$2,$3,a[1],a[3],a[2] } }' Dataset_S2.txt > haploinsufficiencyindex_withimputation.bed`
awk 'BEGIN{OFS="\t"}{if($1 ~ /chr/){split($4,a,"|"); print $1,$2,$3,a[1],a[3],a[2] } }' Dataset_S2.txt > haploinsufficiencyindex_withimputation.bed

### 4. Gene intolerance

1. Download the dataset from [Genic Intolerance](http://chgv.org/GenicIntolerance/data/SCORES_n12_4NR_v16May15.txt)
1. Extract gene name and the observed and expected functional variants ratio (%OEratio)
 11. `awk -F "\t" 'BEGIN{OFS="\t"}{if($19 !~ "NA") print $1,$19}' SCORES_n12_4NR_v16May15.txt > SCORES_n12_4NR_v16May15.txt-OEratioPtile.txt`

### 5. Sanger high resolution CNVs
1. Download the CNV file from [High resolution CNV discovery (Conrad et al, 2010)](ftp://ftp.sanger.ac.uk/pub/project/humgen/cnv/Validated_CNVEs_v5_4Release.txt)
1. Extract CNV info and generate the bed file
 11. `awk 'BEGIN{OFS="\t"}{if($1 != "CNVE") print $2,$3,$4,$1}' conrad.et.al.2010_Validated_CNVEs_v5_4Release.txt > conrad.et.al.2010_Validated_CNVEs_v5_4Release.bed`

### 6. DGV

1. Download DGV variants from [Database of Genomic Variants] (http://dgv.tcag.ca/dgv/docs/GRCh37_hg19_variants_2014-10-16.txt)
2. Generate the bed file.
 11. `awk 'BEGIN{OFS="\t"}{print "chr"$2,$3,$4,$5,$6,$8}' GRCh37_hg19_variants_2014-10-16.txt > dgv_GRCh37_hg19_variants_2014-10-16.tab`

### 7. Curated high quality DGV

1. Download [Supplementary information Table S9 (7.2 MB)] (www.nature.com/nrg/journal/v16/n3/extref/nrg3871-s9.xls) and [Supplementary information Table S10 (3.5 MB)] (www.nature.com/nrg/journal/v16/n3/extref/nrg3871-s10.xls) and convert to tab delimited text files (s9.txt and s10.txt).
2. Extract necessary information and generate bed file.
 11. `awk 'BEGIN{OFS="\t"}{print substr($1,4),$2,$3,$4,$8":"$9":"$10":"$11":"$12":"$15}' s9.tab > cnvMap_stringencyLevel2.bed`
 11. `awk 'BEGIN{OFS="\t"}{print substr($1,4),$2,$3,$4,$8":"$9":"$10":"$11":"$12":"$15}' s10.tab > cnvMap_stringencyLevel12.bed` 

### 8. 1000 Genomes CNVs

1. Download deletions and insertions reported in [1000 genomes project] (ftp://ftp-trace.ncbi.nih.gov/1000genomes/ftp/pilot_data/paper_data_sets/companion_papers/mapping_structural_variation/)
 11. union.2010_06.deletions.sites.vcf.gz and union.2010_06.deletions.sites.vcf.gz.tbi
 11. union.2010_09.TandemDuplications.genotypes.vcf.gz and union.2010_09.TandemDuplications.genotypes.vcf.gz.tbi

### 9. OMIM morbid map

### 10. DECIPHER

1. Download information from [Developmental Disorder Genes](https://decipher.sanger.ac.uk/assets/ddd/ddg2p_20141118.zip)
1. Extract necessary information and create the bed file. 
 11. `awk -F '\t' 'BEGIN{OFS="\t"}{a=$13;b=$14;c=$17; if($13==""){a="NA"} if($14 == ""){b="NA"} if($17 == ""){c="NA"} print $6,a"|"b"|"c }' DDG2P_freeze_with_gencode19_genomic_coordinates_20141118.txt > cnvScan_DDG2P_freeze_with_gencode19_genomic_coordinates_20141118.txt`

### 11. ClinVar

1. Download ClinVar variant file from [ClinVar database] (ftp://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh37/archive/2015/clinvar_20150106.vcf.gz)
 11. clinvar_20150106.vcf.gz
 11. clinvar_20150106.vcf.gz.tbi
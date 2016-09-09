### cnvScan dependencies
* Following python packages are required for the cnvScan implementation
 * pybedtools (version: 0.6.7, ** cnvScan Bedtool object creation method is not optimized for pybedtools v.0.7.0) 
 * pysam (version: 0.8.4*)
 * vcf
 * numpy (version: 1.9.2*)
 * scipy (version: 0.13.3*)

  >*cnvScan is only tested with the specified version.

### Stages in cnvScan implementation
cnvScan can be implemented in four main steps.

1. Formatting CNV results file
1. Creating in-house database
1. Run cnvScan
1. CNV filtration

### 1. Formatting CNV results file

* Generate cnvScan input from ExCopyDepth and ExomeDepth
 * `for f in $(find . -name "*<CNV results file>");
do
echo $f;
awk 'BEGIN{OFS="\t";cnv=""}{if($1 != "start.p") { if($3=="deletion"){cnv=1}else if($3=="duplication"){cnv=3}  split($8,a,":"); split(a[2],b,"-"); print substr(a[1],4),b[1],b[2],cnv,$9}}' $f > ${f:2:7}'_cnvScan.ready.bed';
done`

### 2. Creating in-house database

* In-house database from cnvScan input
 * `for f in $(find . -name "*_cnvScan.ready.bed" -type f);
do
awk 'BEGIN{OFS="\t"}{print $0, substr(FILENAME,3)}' $f >> DB/DB.txt;
done`
 * `sort -k1,1 -k2n,2 -k3n,3  DB/DB.txt >  DB/DB.txt.sorted.bed`
 * `bgzip  DB/DB.txt.sorted.bed` 
 * `tabix -p bed  DB/DB.txt.sorted.bed.gz`

### 3. Run cnvScan

* Run cnvScan with CNV predictions from multiple samples
* Refer to the [Source data page](https://github.com/PubuduSaneth/cnvScan/wiki/Source-data) and create the resource directory that contain source dataset required for CNV annotation. Then, specify the full pathname of the resource directory in mypath text file (available at cnvScan GitHub repository).
 * cnvScan_run.py require three parameters: 
   * 1. cnvScan input file
    * 2. cnvScan output file
    * 3. in-house database file
 * `for f in $(find . -name "*_cnvScan.ready.bed" -type f);
do
wc -l $f;
python cnvScan_run.py $f $f'_cnvScan.out.tab' 'DB/DB.txt.sorted.bed.gz';
done`

### 4. CNV filtration
* Filter cnvScan output file
* cnvScan_run.py can take 3 parameters
 - 1. Quality score
 - 2. Path to the folder with cnvScan output files
 - 3. Tabix indexed candidate gene list (Optional parameter)
 -    Columns in the gene list file are
    + Chromosome<\t>Start<\t>End<\t>PIDD_GENE<\t>Inheritance<\t>Phenotype

 * `python cnvScan_VarFilt.py 10 <path to the cnvScan result files> ` 

#### Test dataset to run cnvScan
* Download the ExomeCopy CNV results files of 14, 1000 genomes exomes and cnvScan inhouse database to test cnvScan
 * [cnvScan test dataset](https://drive.google.com/open?id=0Bzdq1mHGGBescFJoYzFacFV4SnM) 


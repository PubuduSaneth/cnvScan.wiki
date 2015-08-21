# cnvScan
### CNV screening and annotating tool

***


With advances in next generation sequencing technology and analysis methods, single nucleotide variants (SNVs) and indels can be detected with high sensitivity and specificity in exome sequencing data. While recent studies have demonstrated the ability to detect disease-causing copy number variants (CNVs), exonic CNV prediction programs have shown high false positive CNV counts. This high false positive CNV counts is the major limiting factor for the applicability of these programs in clinical studies. Thus, we developed a tool (cnvScan) to improve the clinical utility of computational CNV prediction by reducing the false positive count and providing annotations.

cnvScan consists of two stages: CNV screening and CNV annotation. The screening stage utilizes CNV quality scores reported from prediction programs and further evaluates the quality of CNV calls by using an in-house CNV database. The annotation stage is designed to annotate predicted CNVs with functionally and clinically significant information using different source datasets. In addition, known CNVs within predicted variants were annotated using publicly available CNV datasets. CNV quality scores and annotated information reported from cnvScan can be used to identify non-disease- causing low-quality (false positive) variants from computational CNV predictions.

In summary, cnvScan enables researchers to use different programs to predict CNVs and apply suitable filtration thresholds to remove false positives and non-disease- casing variants. This clearly reduces the time and effort required to detect disease-causing CNVs and improves the clinical utility of exonic CNV prediction.

## cnvScan How to
##### 1. [cnvScan tutorial (cnvScan implementation)](https://github.com/PubuduSaneth/cnvScan/wiki/cnvScan-implementation)
##### 2. [cnvScan resource datasets](https://github.com/PubuduSaneth/cnvScan/wiki/Source-data)
##### 3. [cnvScan output format](https://github.com/PubuduSaneth/cnvScan/wiki/cnvScan-output)

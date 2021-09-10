| File Name: | Description:	| Made from: | Using:	| Needed for:	|
| --- | --- | --- | --- | --- |
| tumor_normal_call.vcf.gz | Output vcf of mutect2 tumor_normal mode	| nf-core : test + test2 recal bams	| mutect2	| filtermutectcalls | 
| tumor_normal_call.vcf.gz.tbi | Index for vcf t/n	| nf-core : test + test2 recal bams	| mutect2 | filtermutectcalls |
| tumor_normal_call.f1r2.tar.gz	| Output table from mutect2 tumor_normal mode | nf-core : test + test2 recal bams	| mutect2	| learnreadorientationmodel |
| test2.pileups.table | Summarises tumor allele counts | nf-core : test2 recal bam	| GetPileupSummaries | calculatecontamination |
| test.pileups.table	| Summarises normal allele counts	| nf-core : test recal bam	| GetPileupSummaries | calculatecontamination |
| test_tumor_normal_call.artifact-prior.tar.gz | Table of artifact priors	| test_tumor_normal_call.f1r2.tar.gz | learnreadorientationmodel |	filtermutectcalls |
| tumor_normal_contamination.table	| Table of contamination estimates	| test + test2 pileups	| CalculateContamination	| filtermutectcalls |
| tumor_normal_segmentation.table | Table of tumor segmentations	| test + test2 pileups	| CalculateContamination |	filtermutectcalls |
| test_genomicsdb	| Genomicsdb workspace (directory)	| nf-core : test.genome.vcf	| genomicsdbimport	| genomicsdbimport, createsompon|


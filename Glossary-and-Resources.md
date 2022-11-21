*WIP*
# Glossary

### **mutation_model**
A model that provides a per base mutation rate for each alternative allele at each base in a gene. This is used to calculate the expected number of mutations at each base given the expected rate and number of individuals of each sex in the cohort. The model used in the publication is described here :https://www.nature.com/articles/ng.3050 and the triplet based mutation rates are here : https://github.com/jeremymcrae/denovonear/tree/master/denovonear/data

### **rates_file**
A file that contains each non-reference position in a gene, annotated with the expected mutation rate for that base from a **mutation_model** and the expected **consequence** annotated by denovonear, vep, or some other predictor.

### **weights**
A variant severity score for each variant based on how deleterious a variant is likely to be. The publication used observed enrichments across mutation consequence classes, presence in a high|low **shet** gene, **CADD** score for missense and nonsense variants, and **missense constraint** information.

### **shet**
shet measures the estimated selective effect of heterozygous PTVs. This is listed in the weights file as True|False based on >=0.15 | <0.15 respectively. The metric is described here https://www.nature.com/articles/ng.3831 http://genetics.bwh.harvard.edu/genescores/selection.html

### **CADD**
CADD scores estimate the pathogenicity of mutations.https://www.nature.com/articles/ng.2892 The publication used version 1.0. https://cadd.gs.washington.edu/download

### **missense constraint**
Regions of missense constraint seen in Exac. See here https://gnomad.broadinstitute.org/help/regional-constraint

# Resources
The rates file used in the publication (B37)can be found here ftp://ftp.sanger.ac.uk/pub/project/ddd/rates
The rates file for B38 is here ftp://ftp.sanger.ac.uk/pub/project/ddd/B38_rates/B38_merged_rates.gz
This B38 file has been generated in the same way as the published rates data in ftp://ftp.sanger.ac.uk/pub/project/ddd/rates.


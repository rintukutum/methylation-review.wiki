## METHODOLOGY
### (A) COMBINATION:
METHOD:
To find the combination of methylation positions which could discriminate case from control, we have applied a multi-variate machine learning (randomForest) approach. First, we tried to build models for a given gene; and lastly, a single model with the best variables (methylation positions per gene). For each model, we have applied feature selection using [Boruta algorithm](https://www.jstatsoft.org/article/view/v036i11). We have used Tentative and Confirmed variables to build a model. The model performance for each gene is reported in [Table 01](https://github.com/rintukutum/methylation-review/blob/master/data/Table-01.csv). We observed the highest accuracy of 80.03% (Case=81.82 and Control=78.13) in ABCG1 based on 65(Case=33, Control=32) samples. We considered this gene as a reference for samples and extracted all the common samples for other genes. The extracted data consist of 32 samples with 180 methylation positions. 

RESULT:
We again performed feature selection resulting in 14 best features to build our final model. We could achieve model accuracy of 93.75%. 

### (B) VARIABILITY:
METHOD: We have used the coefficient of variation as a measure to estimate the variability in methylation position for a given group(Case and Control). We have computed the coefficient of variation for a given gene and compared the variability distribution between the case and the control using a non-parametric test (Wilcox-test). 

RESULT:
There were no significant differences in any gene between the groups. 



# Early Signs of Parkinson's Disease based on Gene Expression in blood

## Introduction
Parkinson's disease affects five million people worldwide. The cause is unknown, and although there is presently no cure, there are treatment options such as medication and surgery to manage its symptoms [1]. Tremor and slow movements develop only after 70% of vulnerable dopaminergic neurons in the substantia nigra have already died. 

## Methods
* Log2Transform
* Differential gene analysis using MAS5. 
* Heatmap 
* Volcano Plot
* Classification (using SVM and rpart)

## Data Description
The 105 samples total (50 Parkinson's disease, 33 with neurodegenerative diseases other than PD, and 22 healthy controls)
with 22,283 probe sets. 
![Data Description](https://github.com/sanchitjain89/CSC7300/blob/master/Project/Data.PNG)

## Results 

### Normalized Box plot
![Normalized Box Plot](https://github.com/sanchitjain89/CSC7300/blob/master/Project/Boxplot.png)

### HeatMap
![HeatMap](https://github.com/sanchitjain89/CSC7300/blob/master/Project/ComplexMas5HMap.png)

### Volcano Plot
![Volcano Plot](https://github.com/sanchitjain89/CSC7300/blob/master/Project/VolcanoPlot.png)

### Classification Based on SVM
![Classification based on SVM](https://github.com/sanchitjain89/CSC7300/blob/master/Project/ClassificationSVM.PNG)

***

### Classification Based on Rpart
![Classification Based on Rpart](https://github.com/sanchitjain89/CSC7300/blob/master/Project/ClassificationRpart.PNG)

## Discussion
Insights into disease-linked processes detectable in peripheral blood are offered by 22 unique genes deferentially expressed in patients with PD versus healthy individuals. ST13 messenger RNA copies are lower in patients with PD than in controls in two independent populations. There was a significant difference of scores in patients with PD versus healthy and disease controls. High scores were significantly associated with increased PD risk. The eight probe sets comprising the molecular multi gene marker were ranked among the highly deferentially expressed genes. If a reliable risk predictor of PD can be developed, this will allow clinical trials of drugs designed to prevent PD or to delay the clinical disease onset

## References
1. [Parkinson's disease foundation](http://www.pdf.org/about_pd). 

2. Clemens R. Scherzer, Aron C. Eklund, Lee J. Morse, Zhixiang Liao, Joseph J. Locascio, Daniel Fefer, Michael A. Schwarzschild, Michael G. Schlossmacher, Michael A. Hauser, Jeffery M. Vance, Lewis R. Sudarsky, David G. Standaert, John H. Growdon, Roderick V. Jensen, and Steven R. Gullans; Molecular markers of early Parkinson's disease based on gene expression in blood; PNAS 2007 104 (3) 955-960; doi:10.1073/pnas.0610204104
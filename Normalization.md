# Normalization

Normalization is known as one of the important pre-processing steps for different types of problem statements [(Patro, S., & Sahu, K. K.,2015)](https://arxiv-org.subzero.lib.uoguelph.ca/abs/1503.06462). There are different types of normalization methods such as scaling, box-cox, ordered quantile (ORQ), Yeo-Johnson, logarithm, and arcsinh normalization transformation.

Here in AllInOne, we tried to use [bestNormalize](https://cran.r-project.org/web/packages/bestNormalize/vignettes/bestNormalize.html#the-lambert-w-x-f-transformation) and [MASS](https://cran.r-project.org/web/packages/MASS/index.html) Packages in a user-friendly way to check the normality of the dataset and select the best normalization method.

> First select Normalization from the Pre-Processing Steps options:

![Norm1](https://user-images.githubusercontent.com/54818071/204342905-af12f71d-6f82-442e-a051-25a15f88675e.PNG)

> Then select The desired number of bins (classes) for the histogram plots as follow:

![Norm2](https://user-images.githubusercontent.com/54818071/204344975-2f465089-ee86-4938-89a9-b921c50ee15d.PNG)


### Results

* ##### Density plot (before and after normalization):


![Norm3](https://user-images.githubusercontent.com/54818071/204346951-55a750e3-d267-423d-a43a-3abb287079e2.png)
















[Home](https://github.com/MohsenYN/AllInOne/wiki)

[Variance Analysis](https://github.com/MohsenYN/AllInOne/wiki/Variance-Analysis)
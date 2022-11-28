# Normalization

Normalization is known as one of the important pre-processing steps for different types of problem statements [(Patro, S., & Sahu, K. K.,2015)](https://arxiv-org.subzero.lib.uoguelph.ca/abs/1503.06462). There are different types of normalization methods such as scaling, box-cox, ordered quantile (ORQ), Yeo-Johnson, logarithm, and arcsinh normalization transformation.

Here in AllInOne, we tried to use [bestNormalize](https://cran.r-project.org/web/packages/bestNormalize/vignettes/bestNormalize.html#the-lambert-w-x-f-transformation) and [MASS](https://cran.r-project.org/web/packages/MASS/index.html) Packages in a user-friendly way to check the normality of the dataset and select the best normalization method.

> First select Normalization from the Pre-Processing Steps options:

![Norm1](https://user-images.githubusercontent.com/54818071/204342905-af12f71d-6f82-442e-a051-25a15f88675e.PNG)

> Then select The desired number of bins (classes) for the histogram plots as follow:

![Norm2](https://user-images.githubusercontent.com/54818071/204344975-2f465089-ee86-4938-89a9-b921c50ee15d.PNG)


### Results

* ##### Density plot, before (left) and after (right) normalization process:


![Norm3](https://user-images.githubusercontent.com/54818071/204349137-01cf8d0c-d7b3-451f-a5f7-57f93e5aa6ec.png)


* ##### Quartile plot, before (left) and after (right) normalization process:
A Q–Q plot is a plot based on estimates (X-axis) and observed (Y-axis) quantiles for the selected dependant/response variable. 


![norm4](https://user-images.githubusercontent.com/54818071/204349154-93fb5e4b-0277-4f08-92a5-d23d34983010.png)

* ##### Performance of the tested normalization methods:

The normality plot is the visualizing out-of-sample estimates of normality. The [bestNormalize](https://cran.r-project.org/web/packages/bestNormalize/vignettes/bestNormalize.html#the-lambert-w-x-f-transformation) function will save the estimated normality statistics that it obtained for each fold and repeat of cross-validation. Users can visualize these relatively easily, which may give some insight into how much the transformation is truly preferred by the normality statistic, or if it doesn’t matter so much as which transformation is chosen. 

![norm5](https://user-images.githubusercontent.com/54818071/204349623-bb1a1f54-5110-42b2-a5a6-aa8e4fae4e3c.png)

More information about each method are available [here](https://cran.r-project.org/web/packages/bestNormalize/vignettes/bestNormalize.html#examples).

##### In the current version of AllInOne, four of the most common normalization methods (arcsinh, Box Cox, Yeo-Johnson, and OrderNorm) will be selected for the further steps:

* ##### Performance of the selected four normalization methods:

Below you can see the original distribution (left) and the new distribution (right) of the selected dependant/response variable based on the selected four normalization methods.

![norm6](https://user-images.githubusercontent.com/54818071/204354279-dc2b16f5-56ff-4e74-a56f-d8b73d7d9f1a.png)

* ##### Best normalization trasnformation:

The [bestNormalize](https://cran.r-project.org/web/packages/bestNormalize/vignettes/bestNormalize.html#the-lambert-w-x-f-transformation) function selects the best transformation according to the Pearson P statistic (divided by its degrees of freedom), as calculated by the nortest package. There are a variety of normality tests, but the benefit of the Pearson P / df is that it is a relatively interpretable goodness of fit test, and the ratio P / df can be compared between transformations as an absolute measure of the departure from normality (if the data follows close to a normal distribution, this ratio will be close to 1). The transformation whose transformed values fit normality the closest according to this statistic (or equivalently, this ratio), is selected by bestNormalize [(more ...)](https://cran.r-project.org/web/packages/bestNormalize/vignettes/bestNormalize.html#examples)..

![norm7](https://user-images.githubusercontent.com/54818071/204354667-f21f879a-0c39-461e-abba-a021f7150a42.png)


[Home](https://github.com/MohsenYN/AllInOne/wiki)

[Variance Analysis](https://github.com/MohsenYN/AllInOne/wiki/Variance-Analysis)
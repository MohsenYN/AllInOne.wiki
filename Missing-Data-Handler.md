# Missing Data Handler

### AllInOne has the ability to check the missing pattern in your dataset and impute the missing data using various imputation methods.

#### Check missing pattern

![Untitled -- Missing values in each trait](https://user-images.githubusercontent.com/54818071/203861457-042196c6-5699-45fb-b949-7afd63d09e8a.png)
![Untitled -- Missing values percentage and pattern (1)](https://user-images.githubusercontent.com/54818071/203861470-5252fb9d-5452-4017-86d7-ea077555e1c2.png)

##### The graph on the upper side has the observation number on X-axis and all dependent/response variables on Y-Axis. 

##### The graph on the lower side has all dependant/response variables on the X-axis and the percentage of missing data on the Y-axis. the Dark blue shows the percentage of existing data and the yellow shows the percentage of missing data points in the dataset.

#### You can also have access to the descriptive statistic of each dependent/response variable:

![image](https://user-images.githubusercontent.com/54818071/203862240-526e1fed-fffd-43fe-a7b1-d5f016eadb92.png)

* Label: Variable name
* n: Number of available/existing data points
* missing_n: Number of missing data points
* missing_percent: Percentage of missing data points over the total n
* mean: Mean of the variable
* sd: Standard deviation of the variable
* min: Minimum value in the variable 
* quartile_25: Bottom Quartile
* median: Median of the variable
* quartile_75: Third quartile
* max: Maximum value in the variable

#### Impute Missing Value

AllInOne uses the power of the [mice](https://github.com/amices/mice) package to impute the missing data points using the following imputation methods:

* Remove Missing Point method simply removes all the missing data points.
* [Predictive Mean Matching](https://www.section.io/engineering-education/predictive-mean-matching/#:~:text=Predictive%20Mean%20Matching%20(PMM)%20is,singular%20imputations%20or%20multiple%20imputations.) (PMM) is a technique of imputation that estimates the likely values of missing data by matching to the observed values/data ([More...](https://stefvanbuuren.name/fimd/sec-pmm.html)).
* [Weighted predictive mean matching](https://search.r-project.org/CRAN/refmans/miceadds/html/mice.impute.weighted.pmm.html) can impute missing data by predictive mean matching or normal linear regression using sampling weights ([More...](https://bmcmedresmethodol.biomedcentral.com/articles/10.1186/s12874-020-00948-6)).
* [Random sample from observed values](https://github.com/solegalli/feature-engineering-for-machine-learning/blob/main/Section-04-Missing-Data-Imputation/04.07-Random-Sample-Imputation.ipynb) consists of taking random observations from the pool of available data and using them to replace the NA.
([More...](https://journals-sagepub-com.subzero.lib.uoguelph.ca/doi/abs/10.1177/0049124100028003003)).
* [Classification and regression trees](https://stefvanbuuren.name/fimd/sec-cart.html) (CART) models seek predictors and cut points in the predictors that are used to split the sample. The cut points divide the sample into more homogeneous subsamples which would be more useful in predicting the missing data points ([More...](https://link-springer-com.subzero.lib.uoguelph.ca/article/10.1007/s00038-011-0315-z)).
* [Random forest imputations](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5796790/) have the desirable properties of being able to handle mixed types of missing data, they are adaptive to interactions and nonlinearity, and have the potential to scale to big data settings ([More...](https://bmcmedresmethodol.biomedcentral.com/articles/10.1186/s12874-020-01080-1#:~:text=Missing%20data%20are%20common%20in,require%20specification%20of%20parametric%20models.)).
* [Unconditional mean imputation](https://www.lancaster.ac.uk/stor-i-student-sites/tessa-wilkie/2020/05/01/missing-data-part-ii-what-to-do-with-missing-data/#:~:text=Unconditional%20Mean%20Imputation,-The%20first%20method&text=You%20take%20the%20mean%20of,those%20that%20we%20do%20observe.) basically takes the mean of the observed data and imputes any missing values with it ([More...](https://www-sciencedirect-com.subzero.lib.uoguelph.ca/science/article/pii/S0895435606001983)).
* [Bayesian linear regression](https://rdrr.io/cran/mice/src/R/mice.impute.norm.R) Calculates imputations for univariate missing data by Bayesian linear regression, also known as the normal model ([More...](https://www-tandfonline-com.subzero.lib.uoguelph.ca/doi/abs/10.1198/jasa.2009.ap08629)).
* [Linear regression ignoring model error](https://stefvanbuuren.name/fimd/sec-modelform.html) is useful for large datasets where sampling variance is not an issue. It could be useful to select this method, which does not draw regression parameters and is thus simpler and faster ([More...](https://onlinelibrary-wiley-com.subzero.lib.uoguelph.ca/doi/full/10.1002/bimj.201000140)).
* [Linear regression using bootstrap](https://search.r-project.org/CRAN/refmans/mice/html/mice.impute.norm.boot.html) imputes univariate missing data using linear regression with bootstrap ([More...](https://bmcmedresmethodol-biomedcentral-com.subzero.lib.uoguelph.ca/articles/10.1186/1471-2288-7-33)).
* [Linear regression predicted values](https://search.r-project.org/CRAN/refmans/mice/html/mice.impute.norm.predict.html) imputes the "best value" according to the linear regression model, also known as regression imputation ([More...](https://onlinelibrary-wiley-com.subzero.lib.uoguelph.ca/doi/abs/10.2307/3316009)).
* [Lasso linear regression](https://search.r-project.org/CRAN/refmans/mice/html/mice.impute.lasso.select.norm.html) imputes univariate missing data using Bayesian linear regression following a preprocessing lasso variable selection step.
([More...](https://bmcmedresmethodol-biomedcentral-com.subzero.lib.uoguelph.ca/articles/10.1186/1471-2288-14-116)).

![impute1](https://user-images.githubusercontent.com/54818071/204049773-8f921276-d8d1-46f8-a3e2-09b277e1c326.PNG)


##### In order to select the appropriate method under Select the imputation method.

##### The number of imputations can be specified under Specify the number of imputation option. 

##### The number of iterations in each imputation can be specified under Specify the number of iteration option. 

##### In order to get the same results every time, you can set a seed number under Specify the seed number option.

##### You can let methods to remove/ not remove any collinearity effects among your response/dependent variables.

#### Results

##### Box and whisker plot:

In a [box and whisker plot](https://www150.statcan.gc.ca/n1/edu/power-pouvoir/ch12/5214889-eng.htm): The left and right sides of the box are the lower and upper quartiles. The box covers the interquartile interval, where 50% of the data is found. Here, the blue box plot shows the observed data, and the red plot showes the imputation distribution of the predicted data points. The X-axis is the number of imputations and Y-axis is the response/dependent variable.

![Untitled -- Box-and-whisker plots ](https://user-images.githubusercontent.com/54818071/204049808-5e0036b5-1026-464b-b87d-3da401437e02.png)


##### Density plot based on the number of multiple imputations:

Here, the blue plot shows the observed data, and the red plot shows the density of the predicted data points. The X-axis is the number of imputations and Y-axis is the response/dependent variable. the X-axis is the response/dependent variable and the y-axis shows the probability density function for the kernel density estimation.

![Untitled -- Density plot based on the number of multiple imputations](https://user-images.githubusercontent.com/54818071/204049821-4e4e0650-2e67-4799-8612-836a7b646e4d.png)


##### Mean of the imputed variables based on the number of multiple imputations:

Here, plots on the left side are the mean, and the right plots are the standard deviation (SD) of the response/dependent variables. Each color represents the number of imputations, and Y-axis is the response/dependent variable. Basically, the mean of the predicted data points, along with its SD value, can be seen in each imputation set.

![Untitled -- Mean of the imputed variables based on the number of multiple imputations  ](https://user-images.githubusercontent.com/54818071/204049832-735ae4fa-e912-471d-8054-ec5fd23231ed.png)


##### Strip plot based on the number of multiple imputations:

Here, the X-axis is the number of imputations, and Y-axis is the response/dependent variable. the blue dots show the observed data, and the red dots show the predicted data points.

![Untitled -- Strip plot based on the number of multiple imputations  ](https://user-images.githubusercontent.com/54818071/204049836-9b030eca-71ac-46d1-9a9d-dbca6072ea61.png)

##### AllInOne also produces the missing imputation dataset and you have the option to substitute the dataset with the previous one.


[Home](https://github.com/MohsenYN/AllInOne/wiki)

[Data Visualization](https://github.com/MohsenYN/AllInOne/wiki/Data-Visualization)
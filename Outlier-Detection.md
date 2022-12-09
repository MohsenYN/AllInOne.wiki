# Outlier Detection

According to the [National Institute of Standards and Technology](https://www.nist.gov/), an outlier is an observation that lies an abnormal distance from other values in a random sample from a population. In a sense, this definition leaves it up to the analyst (or a consensus process) to decide what will be considered abnormal.

### Quantile

Commonly, outliers are detected using data quantiles as the minimum and maximum threshold for detecting outliers:

The box plot is a graphical display that is useful for describing the behavior of data in the middle as well as at the ends of the distributions. The box plot displays the median, lower quartile, and upper quartile of data (commonly defined as the 25th and 75th percentiles). The interquartile range (Q3 - Q1) is the difference between the lower (Q1) quartile and upper quartile (Q3).

In brief, box plot is created by calculating the:

* lower inner fence: Q1 - 1.5*IQ
* lower outer fence: Q1 - 3*IQ
* upper inner fence: Q3 + 1.5*IQ
* upper outer fence: Q3 + 3*IQ

A point beyond an inner fence and an outer fence is named a mild and extreme outlier, respectively.

[More...](https://towardsdatascience.com/why-1-5-in-iqr-method-of-outlier-detection-5d07fdc82097)

### Cook's distance

Based on the article published in [Towards Data Science](https://towardsdatascience.com/identifying-outliers-in-linear-regression-cooks-distance-9e212e9136a), Cook’s Distance is an estimate of the influence of a data point. It takes into account both the leverage and residual of each observation.

In general, Cook’s Distance is a summary of how much a regression model changes when the ith observation is removed.

If you would like to know more about Cook's distance, click [here](https://towardsdatascience.com/outlier-detection-in-regression-using-cooks-distance-f5e4954461a0).

## Run outlier detection in AllInOne

You can detect outliers in your dataset by selecting the outlier Detection option from the Data Pre-Processing bar on the left side of the app:

![outlier0](https://user-images.githubusercontent.com/54818071/203853897-8cb2376c-050d-4524-820f-b31486a8f1a2.PNG)

### Quantile

* From the quantile menu, you can detect outliers based on each independent/factor variable.
* In addition, you can change the lower (Q1) quartile and upper quartile (Q3) percentiles.

![outlier1](https://user-images.githubusercontent.com/54818071/203854959-e5ba2e8b-2ed3-4d8b-9453-e61d9ffa2b2b.PNG)


#### Results

* After clicking on the Run button, you will face a message indicating the number of outliers detected in your dataset.
* Rows containing outliers are highlighted in the table.
* Now you can see more options on the left side of the app.

> You can select the row of the outlier by 'Select Outlier' option:

![outlier3](https://user-images.githubusercontent.com/54818071/203856397-88fc0b47-ac89-49a7-90ae-0666cb437990.PNG)


> You can filter the row of the outlier based on another independent/factor variable:

![outlier4](https://user-images.githubusercontent.com/54818071/203856484-76e9caa4-7f79-467e-aabe-8a22749dd620.PNG)

> You can also change the outlier value here:

![outlier5](https://user-images.githubusercontent.com/54818071/203856548-ba3ef04a-5c46-491c-a938-65771ae41f68.png)

> You have an option of removing all detected outliers using the Auto Refine Outliers button:

![outlier6](https://user-images.githubusercontent.com/54818071/203856761-49098700-11a3-4e0c-9030-251347638939.PNG)

> AllInOne automatically creates boxplots for you, click on the See Plots or go to the Results bar, and select Outlier from the Results folder:

![outlier7](https://user-images.githubusercontent.com/54818071/203857334-58bee00b-fa11-48ca-ab2e-015e8fee5180.PNG)


### Cook's Distance
* Most of the codes for Cook's distances are extracted from [here](https://cran.r-project.org/web/packages/olsrr/vignettes/influence_measures.html#:~:text=Cook's%20distance%20was%20introduced%20by,y%20value%20of%20the%20observation.) with some level of modifications.
* From the Cook's Distance menu, you can detect outliers based on different independent/factor variables.
* Note: You can detect outliers for one dependant/response variable at a time.

![outlier2](https://user-images.githubusercontent.com/54818071/203853740-278b8995-f0a8-49d2-87a3-ca6704539bc1.PNG)

#### Results

![outlier8](https://user-images.githubusercontent.com/54818071/203858888-b38e2fc5-ca3b-4077-8c59-ac7cb1645aae.PNG)

![outlier9](https://user-images.githubusercontent.com/54818071/203859216-28116771-f33b-49ca-874a-9855149189aa.PNG)

**General rule of thumb is that D(i) > 4/n is a good threshold for determining highly influential points as outliers** 

![outlier10](https://user-images.githubusercontent.com/54818071/203859217-71ef1f69-f74b-4268-bf58-d5cefe3d6c6b.PNG)

![outlier11](https://user-images.githubusercontent.com/54818071/203859218-27c5fa5d-cafc-4251-9414-c6f2fe419e5a.PNG)

* For more information, please visit [here](https://cran.r-project.org/web/packages/olsrr/vignettes/influence_measures.html#:~:text=Cook's%20distance%20was%20introduced%20by,y%20value%20of%20the%20observation.).



[Home](https://github.com/MohsenYN/AllInOne/wiki)

[Missing Data Handler](https://github.com/MohsenYN/AllInOne/wiki/Missing-Data-Handler)
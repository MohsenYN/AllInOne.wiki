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

### Cook's distance

Based on the article published in [Towards Data Science](https://towardsdatascience.com/identifying-outliers-in-linear-regression-cooks-distance-9e212e9136a), Cook’s Distance is an estimate of the influence of a data point. It takes into account both the leverage and residual of each observation.

In general, Cook’s Distance is a summary of how much a regression model changes when the ith observation is removed.

If you would like to know more about Cook's distance, click [here](https://towardsdatascience.com/outlier-detection-in-regression-using-cooks-distance-f5e4954461a0).

## Run outlier detection in AllInOne

You can detect outliers in your dataset by selecting the outlier Detection option from the Data Pre-Processing bar on the left side of the app:

![outlier0](https://user-images.githubusercontent.com/54818071/203853897-8cb2376c-050d-4524-820f-b31486a8f1a2.PNG)

### Quantile

![outlier1](https://user-images.githubusercontent.com/54818071/203854959-e5ba2e8b-2ed3-4d8b-9453-e61d9ffa2b2b.PNG)

* From the quantile menu, you can detect outliers based on each independent/factor variable.
* In addition, you can change the lower (Q1) quartile and upper quartile (Q3) percentiles.

#### Results

After clicking on the Run button, you will face a message indicating the number of outliers detected in your dataset. 



### Cook's Distance

![outlier2](https://user-images.githubusercontent.com/54818071/203853740-278b8995-f0a8-49d2-87a3-ca6704539bc1.PNG)






[Home](https://github.com/MohsenYN/AllInOne/wiki)

[Summary and Structure](https://github.com/MohsenYN/AllInOne/wiki/Summary-and-Structure)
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

* Remove Missing Point
* Predictive mean matching
* Weighted predictive mean matching
* Random sample from observed values'
* Classification and regression trees
* Random forest imputations
* Unconditional mean imputation
* Bayesian linear regression
* Linear regression ignoring model error
* Linear regression using bootstrap
* Linear regression predicted values
* Lasso linear regression
* Lasso select and linear regression









[Home](https://github.com/MohsenYN/AllInOne/wiki)

[Data Visualization](https://github.com/MohsenYN/AllInOne/wiki/Data-Visualization)
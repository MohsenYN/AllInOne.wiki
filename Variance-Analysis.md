# Variance Analysis
Analysis of variance (ANOVA ) is known as one of the important statistical techniques widely used to analyze the differences among means. The basis of the ANOVA technique was developed by the statistician Ronald Fisher and is used to assess the variation among and between groups.

Here in AllInOne, You can select the Variance Analysis option from Pre-Processing Steps:

![AV1](https://user-images.githubusercontent.com/54818071/204358062-37c19fe7-ab85-441a-9cb9-8c14ecf4babc.PNG)


and run spatial analysis and mixed analysis, as well as calculate heritability:

![AV2](https://user-images.githubusercontent.com/54818071/204358426-0eb11c2c-a1f6-4561-aba1-37e7a6fb2b33.PNG)


### Spatial analysis

Spatial analysis is an important analysis method used to correct the possible spatial effects in the experiment. Recently, [Rodriguez-Alvarez et al. (2018)](https://www.sciencedirect.com/science/article/pii/S2211675317301070?via%3Dihub) introduced new spatial analysis methods, called "spatial variation explicitly using 2D P-splines" to better control the spatial effects. AllInOne uses the power of [SpATS](https://cran.r-project.org/web/packages/SpATS/index.html) R package to run a spatial analysis of field trials with splines. 

#### Overview of spatial analysis in AllInOne:

* Dependent/response variable: Select the response variable that you are going to work with.
* Genotype variable: Select the column containing genotype names.
* Row variable: Select the column containing Row numbers.
* Column variable: Select the column containing Column numbers.
* Fixed effects: Select fixed variables in your analysis.
* If you have interaction for fixed effects; please select interacted columns two by two.
* Fixed equation: the overall shape of the fixed effect equation. You are able to edit the final equation here.
* Random effects: Select random variables in your analysis.
* If you have interaction for random effects; please select interacted columns two by two.
* Random equation: the overall shape of the random effect equation. You are able to edit the final equation here.

![AV3](https://user-images.githubusercontent.com/54818071/204366974-25d74ed1-2cc8-4bed-aea3-45864a8b16eb.PNG)

#### Results:

* Raw Value
Here, you can see the raw value of the selected dependent/response variable based on the row and column number:

![Untitled -- Spatial analysis -- Raw Value ( Yield )](https://user-images.githubusercontent.com/54818071/204568196-0f252ba1-66d9-40fd-9c66-c86c915fa200.png)


* Fitted Value
Here, you can see the fitted value of the selected dependent/response variable based on the row and column number:

![Untitled -- Spatial analysis -- Fitted Value ( Yield )](https://user-images.githubusercontent.com/54818071/204568226-954127cb-74ab-43a0-b6d3-92e277b2be42.png)


* Residual Value
Here, you can see the residual value of the selected dependent/response variable based on the row and column number:

![Untitled -- Spatial analysis -- Residual Value ( Yield )](https://user-images.githubusercontent.com/54818071/204568265-a9530779-f66a-42ef-b7c7-9ff39efd2dda.png)

In addition, Spatial analysis results are available in two tables: 

1) Spatial analysis of the selected dependent/response variable:

![AV4](https://user-images.githubusercontent.com/54818071/204369425-5dcf3704-5b4d-4d29-a02a-180e409a915e.PNG)

#### NOTE: You can use the spatial analysis table as the main dataset or use it for mixed analysis/heritability by clicking on the following option:

![AV6](https://user-images.githubusercontent.com/54818071/204369963-ad71c9f4-17ec-4c3a-bc5b-a511bd79a2bb.PNG)

2) Spatial analysis parameter dependent/response variable:

![AV5](https://user-images.githubusercontent.com/54818071/204369447-2951acb2-78b6-4226-9434-d4119154682c.PNG)


### Mixed Analysis

Mixed model analysis is known as one of the most commonly used methods in agriculture to analyze the variance of both fixed and random effects.

#### Overview of mixed Analysis in AllInOne:

* Dependent/response variable: Select the response variable that you are going to work with.
* Intercept: The intercept parameter can be 1 (with intercept) or 0/-1 (without intercept). For estimating BLUE, the intercept should be 0. For estimating BLUP, the intercept should be 1.
* Cofactor variable (if there is any): You can use any numerical cofactor (One at a time).
* Genotype variable: Select the column containing genotype names.
* Fixed variable(s): Select fixed variables in your analysis.
* If you have interaction for fixed effects; please select interacted columns two by two.
* Fixed equation: the overall shape of the fixed effect equation. You are able to edit the final equation here.
* Random variable(s): Select random variables in your analysis.
* If you have interaction for random effects; please select interacted columns two by two.
* Random equation: the overall shape of the random effect equation. You are able to edit the final equation here.

![AV7](https://user-images.githubusercontent.com/54818071/204374696-984df8e2-7dc6-44f1-a5f7-99a533f615c4.PNG)

Here, you have three scenarios for analyzing your data:

#### 1) Selecting all variables as fixed effects:

![image](https://user-images.githubusercontent.com/54818071/204375205-513c92b7-10c3-4cac-95a2-33702be8c16d.png)

##### Results

* Summary of the model:

![image](https://user-images.githubusercontent.com/54818071/204375747-44163bfe-a9e2-4b98-9c18-eac86b7bfaf1.png)

* Predicted vs Residual plot:

![image](https://user-images.githubusercontent.com/54818071/204375895-7818d289-2cbe-4c9f-9d1a-24fe0f1e588a.png)

* Quartile plot:

![image](https://user-images.githubusercontent.com/54818071/204376010-ee3e6150-731d-451a-b65a-fee4975a53f5.png)

* Full ANOVA table (All fixed):

![image](https://user-images.githubusercontent.com/54818071/204376146-c56d4499-924a-4156-b383-7f5dee6e3bce.png)

* Predicted value after extracting residuals for each data point:

![image](https://user-images.githubusercontent.com/54818071/204376438-0d5e2d7c-eee3-46f7-b09d-5f8439552893.png)

* Shapiro Wilk normality test:

![image](https://user-images.githubusercontent.com/54818071/204376307-a8f1fabe-0e4e-4e20-90f6-14a4bd20b780.png)


#### 2) Selecting fixed and random effects variables:

![image](https://user-images.githubusercontent.com/54818071/204375310-c5381a07-f9a0-4b8e-ae77-d66397aaa07c.png)

##### Results

In addition to the results mentioned above,

* Normality distribution:

![Untitled -- Raw Value ( Yield )](https://user-images.githubusercontent.com/54818071/204376753-334ccd3e-c9c5-4633-81eb-bec33b66f325.png)

* Anova table (Random effect):

![image](https://user-images.githubusercontent.com/54818071/204376861-297433f4-00c5-42a1-b1c1-72832b399908.png)

* Best Linear Unbiased Estimator (BLUE) value of the fixed effect variable:

![image](https://user-images.githubusercontent.com/54818071/204376989-7bfe703e-5776-4060-8ac7-69811fd7c04a.png)


#### 3) Selecting all variables as random effects:

![image](https://user-images.githubusercontent.com/54818071/204375427-bc477fa9-60fa-4bd6-9b4c-6906ce3b39a9.png)

##### Results

In addition to the summary of the model,

* Variance Proportion (Plot):

![Untitled -- Variance Porportion](https://user-images.githubusercontent.com/54818071/204380757-132d79d6-6445-4b1f-b704-90bd03afe9d2.png)

* Variance Proportion (Table):

![image](https://user-images.githubusercontent.com/54818071/204377636-a2b6a069-641f-4d8f-8d7b-2de5a5030b4e.png)

##### grp: Group/Source of variations
##### Variance: Total variance
##### Std.Dev: Standard deviation
##### VarSum: Sum of the variance
##### Pro.Var.Comp: Variance Proportion (%)

* Best Linear Unbiased Prediction (BLUP) value of the random effect variable:

![image](https://user-images.githubusercontent.com/54818071/204377985-d43f3ee3-bd6d-4b92-9c3f-3255d39a53a7.png)


### Heritability

In the current version of AllInOne, users are able to estimate the broad-sense heritability which is defined as the ratio of genetic variance to phenotypic variance.

#### Overview of Heritability in AllInOne:

* Independent/factor variable: Select the Independent/factor variables that you would like to have in the heritability equation.
* If you have interaction effects; please select interacted columns two by two.
* Genotype column: Select the column containing genotype names.
* Equation: the overall shape of the heritability equation. You are able to edit the final equation here.

![image](https://user-images.githubusercontent.com/54818071/204379273-0b96f5da-7a58-47b8-949f-03bc43152c01.png)

##### Results

* Heritability (Plot):

![Untitled --  Heritability](https://user-images.githubusercontent.com/54818071/204379864-ad987436-aca6-4989-b9e6-6fbed312b628.png)

* Heritability (Table):

![image](https://user-images.githubusercontent.com/54818071/204379762-78ac1048-fd59-4efd-a7b5-0110e2e948b8.png)

##### Dtraits: Independant/response varibales
##### h: Heritability value



[Home](https://github.com/MohsenYN/AllInOne/wiki)
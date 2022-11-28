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


* Fitted Value
Here, you can see the fitted value of the selected dependent/response variable based on the row and column number:


* Residual Value
Here, you can see the residual value of the selected dependent/response variable based on the row and column number:


In addition, Spatial analysis results are available in two tables: 

1) Spatial analysis of the selected dependent/response variable:

![AV4](https://user-images.githubusercontent.com/54818071/204369425-5dcf3704-5b4d-4d29-a02a-180e409a915e.PNG)

#### NOTE: You can use the spatial analysis table as the main dataset or use it for mixed analysis/heritability by clicking on the following option:

![AV6](https://user-images.githubusercontent.com/54818071/204369963-ad71c9f4-17ec-4c3a-bc5b-a511bd79a2bb.PNG)

2) Spatial analysis parameter dependent/response variable:

![AV5](https://user-images.githubusercontent.com/54818071/204369447-2951acb2-78b6-4226-9434-d4119154682c.PNG)


### Mixed Analysis








[Home](https://github.com/MohsenYN/AllInOne/wiki)
# Normalization

Normalization is known as one of the important pre-processing steps for different types of problem statements [(Patro, S., & Sahu, K. K.,2015)](https://arxiv-org.subzero.lib.uoguelph.ca/abs/1503.06462). There are different types of normalization methods such as scaling, box-cox, ordered quantile (ORQ), Yeo-Johnson, logarithm, and arcsinh normalization transformation.

Here in AllInOne, we tried to use [bestNormalize](https://cran.r-project.org/web/packages/bestNormalize/vignettes/bestNormalize.html#the-lambert-w-x-f-transformation) and [MASS](https://cran.r-project.org/web/packages/MASS/index.html) Packages in a user-friendly way to check the normality of the dataset and select the best normalization method.

> First select Normalization from the Pre-Processing Steps options:

![Norm1](https://user-images.githubusercontent.com/54818071/204342905-af12f71d-6f82-442e-a051-25a15f88675e.PNG)

> Then select The desired number of bins (classes) for the histogram plots as follow:

![Norm2](https://user-images.githubusercontent.com/54818071/204344975-2f465089-ee86-4938-89a9-b921c50ee15d.PNG)


### Results










![Yield-B-normality quantiles (after)](https://user-images.githubusercontent.com/54818071/204055019-1e099dc7-9463-4eea-a093-58b65d30fedc.png)
![Yield-B-normality quantiles (before)](https://user-images.githubusercontent.com/54818071/204055022-dc771afe-dccf-4673-ae26-7b6293421669.png)
![Yield-Density plot (Normalized data)](https://user-images.githubusercontent.com/54818071/204055023-19b23bef-77ab-43a6-a553-7a4f553452c5.png)
![Yield-Density plot (Original data)](https://user-images.githubusercontent.com/54818071/204055024-68fa9be0-d7a3-4bc9-8ba2-2003c7de471d.png)
![Yield-normality approaches (box plot)](https://user-images.githubusercontent.com/54818071/204055025-b0b4f0cd-2554-4af0-8e20-5d2b42b6fbe0.png)
![Yield-normality approaches](https://user-images.githubusercontent.com/54818071/204055026-cf8aa806-9faa-49af-a08b-f0c9753733df.png)
![Yield-normality plot (after normalization)](https://user-images.githubusercontent.com/54818071/204055027-30d975dc-abbb-4670-ac56-88fcdee34ea8.png)
![Yield-normality plot (before normalization)](https://user-images.githubusercontent.com/54818071/204055028-856b0abd-9cf3-4e10-b60b-43f36302ddd3.png)
![Yield-normality plot (best normalization approach)](https://user-images.githubusercontent.com/54818071/204055029-bf040522-373b-4055-8212-b4bee964c9a6.png)
![Yield-normality quantiles (after)](https://user-images.githubusercontent.com/54818071/204055030-d6c8cc61-54a0-46d8-bfeb-c351da9aaa47.png)
![Yield-normality quantiles (before)](https://user-images.githubusercontent.com/54818071/204055031-162b8021-cd15-43d5-b3b1-dbeecfb9e0ba.png)








[Home](https://github.com/MohsenYN/AllInOne/wiki)

[Variance Analysis](https://github.com/MohsenYN/AllInOne/wiki/Variance-Analysis)
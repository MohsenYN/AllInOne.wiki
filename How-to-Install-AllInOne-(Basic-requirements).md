# Basic requirements

## In order to install and run AllInOne locally, you need to install:

* [R](https://cran.r-project.org/) version 4.0.0 or later
* [Rstudio](https://posit.co/download/rstudio-desktop/)

## Open [Rstudio](https://posit.co/download/rstudio-desktop/):
![R S1](https://user-images.githubusercontent.com/54818071/203849296-cb17380f-30e7-43cb-b355-955bf2e376bb.PNG)

## Click on the package on the bottom right of the [Rstudio](https://posit.co/download/rstudio-desktop/):
![R S2](https://user-images.githubusercontent.com/54818071/203849393-1dba0e0a-15e9-4b45-a9f9-1bf916766261.PNG)

## In the package section, install [remotes](https://cran.r-project.org/web/packages/remotes/index.html) R package as follows:
![R S6](https://user-images.githubusercontent.com/54818071/203849916-c3ebd0e4-d66c-4a5f-9495-44c9e3a57b4c.PNG)
![R S7](https://user-images.githubusercontent.com/54818071/203849918-f1c71bc2-fcfb-4aa3-a6d0-ae7d7531149d.PNG)

As an alternative option:

``` r
install.packages("remotes")
```

## In the package section, search for the following packages and make sure they are updated:

* [golem](https://github.com/ThinkR-open/golem) R package version 0.3.4 or later:

* [shinydashboard](https://rstudio.github.io/shinydashboard/) R package version 0.7.2 or later

* [shinydisconnect](https://github.com/daattali/shinydisconnect) R package version 0.1.0 or later

* [shinyjs](https://deanattali.com/shinyjs/) R package version 2.1.0 or later

* [SpATS](https://cran.r-project.org/web/packages/SpATS/index.html) R package version 1.0-16 or later

![R S3](https://user-images.githubusercontent.com/54818071/203849483-a404d17a-9102-4bd1-96d8-6a6e7af1b21d.PNG)
![R S4](https://user-images.githubusercontent.com/54818071/203849493-1bddebba-2429-4717-b1f8-30561c60ff1c.PNG)


As an alternative option:

``` r
install.packages(c("remotes","golem","shinydashboard","shinydisconnect","shinyjs"))
```

## If the packages are not updated, you can remove the package and let AllInOne install the new version:
![R S5](https://user-images.githubusercontent.com/54818071/203849565-7305a284-9573-4224-8b4b-910d800b5f77.PNG)


[Home](https://github.com/MohsenYN/AllInOne/wiki)

[How to Install AllInOne (Install AllInOne)](https://github.com/MohsenYN/AllInOne/wiki/How-to-Install-AllInOne-(Install-AllInOne))
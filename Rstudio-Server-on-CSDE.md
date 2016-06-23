CSDE maintains Rstudio Servers on three nodes: libra, union, and nori. To access these, point a web browser to one of these:

* https://libra.csde.washington.edu:8787
* https://union.csde.washington.edu:8787
* https://nori.csde.washington.edu:8787

All three use your CSDE id/pass, not the UWNETID/pass.

Make sure that your R library is set up with all the necessary packages on CRAN using:
```r
install.packages("EpiModel", dependencies = TRUE)
```

On these servers, we can use the `devtools` package to install Github repositories:
```r
install.packages("devtools")
devtools::install_github("statnet/EpiModelHPC")
devtools::install_github("statnet/EpiModelHIVmsm")
```

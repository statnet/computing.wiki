CSDE maintains Rstudio Servers on three nodes: libra, union, and nori. To access these, point a web browser to one of these:

* https://libra.csde.washington.edu:8787
* https://union.csde.washington.edu:8787
* https://nori.csde.washington.edu:8787

Currently, libra and union require logins with your CSDE id/pass, while the nori login is the UW netid.

Make sure that your R library is set up with all the necessary packages on CRAN and public Github repositories using:
```r
install.packages("statnet")
install.packages("devtools")
devtools::install_github("statnet/EpiModel")
devtools::install_github("statnet/EpiModelHPC")
```

Finally, clone the Github repository for CAMP. Create a New Rstudio project associated with the Github repository and clone the repository. Make sure that the `mardham2` package builds from the repository: select the appropriate mardham2 folder as the package source in the Project options. 

Our shared project folder on CSDE will contain our shared R and bash scripts, as well as the .Rdata files to store the inputs and outputs for simulation and analysis. You can navigate to this folder in Rstudio by clicking on the `...` button on the Files tab and entering this location:
```
/net/proj/camp/
```

Each subfolder within this shared directory will contain a self-contained set of files and subdirectories to be transferred to Hyak.
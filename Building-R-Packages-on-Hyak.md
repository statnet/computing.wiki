This page describes how to install R packages on Hyak, which requires some specific steps to login to build nodes. The second section discusses how to use Github repositories on Hyak and build R package from local clones of our packages.

## Types of Hyak Nodes
There are three types of nodes on Hyak, and they should be used accordingly:

1. *Login nodes* are the nodes that one arrives at when ssh'ing into Hyak. Because they have internet access, these nodes should be used for transferring data between Hyak and CSDE. They are also the nodes from which we submit simulation jobs with `qsub`, as well as monitor those jobs. These nodes should not be used for computationally intensive work, like simulations, or even small-scale jobs like building R packages.
2. *Build nodes* are nodes specifically meant to be occupied for building software like R packages. They may be used for small-scale jobs like building, and are connected to the internet, so can easily be used to install R packages from within `R` using the standard `install.packages()` function. They should only be used in an "interactive mode", where package installation is done manually (i.e., rather than submitting batch jobs). To connect to a build node, use the `build` alias that was set up in Step 1.
3. *Compute nodes* are nodes to be used for large-scale simulation jobs. Of the roughly 900 compute nodes on Hyak, CSDE "owns" 14 of them and the rest are owned by other research groups. The next tutorial will detail how to submit simulation jobs to either CSDE nodes, other compute nodes, or both.

## R Packages on CRAN

To get started building your personal R library on Hyak, log on to a build node.
```sh
build
```

Software like R is loaded in a "module". You can see all the available modules on Hyak with:
```sh
module available
```

To load R, load the R module (there may a more current R version; it's your preference but more up-to-date is better):
```sh
module load r_3.2.0
```

Type `R` in the terminal to start R. Start installing packages interactively on CRAN as usual. Start with the `devtools` package. If everything worked then you should see no error messages during the installation.
```r
install.packages("devtools")
```

Now install all of Statnet:
```r
install.packages("statnet")
```
Install everything else you use on a regular basis at this point, including `knitr`, `shiny`, and anything else.

One other package that you should install is `Rmpi`, which requires a different installation process. Quit `R` and  enter the following in the shell:
```sh
wget http://cran.r-project.org/src/contrib/Rmpi_0.6-5.tar.gz
module load r_3.2.0 icc_15.0.2-ompi_1.8.4
R CMD INSTALL Rmpi_0.6-5.tar.gz --configure-args="--with-Rmpi-include=/sw/openmpi-1.8.4_icc-15.0.2/include --with-Rmpi-libpath=/sw/openmpi-1.8.4_icc-15.0.2/lib --with-Rmpi-type=OPENMPI" --no-test-load
rm Rmpi_0.6-5.tar.gz
```

## R Packages on Github
Many of the packages that we use are not hosted on CRAN, only on Github. 

### Public Repositories
To install packages hosted on *public repositories* in Github, like `EpiModel`, use the `install_github` function in the `devtools` package. You will need to do this on a build node, just like the CRAN packages above; this should not be done on the login nodes.
```r
devtools::install_github("statnet/EpiModel")
devtools::install_github("statnet/EpiModelHPC")
```

### Private Repositories
To install packages hosted on *private repositories* in Github for which you are a member, like **Camp**, the first step is to clone the repository. Go to your home directory and then load the Git module:
```sh
cd
module load git_2.4.4
```

Then clone the repository for Camp. To do this without having to enter your Github.com password everytime, you need to copy your ssh key to Github.com following [these instructions](https://help.github.com/articles/generating-ssh-keys/#platform-linux).
```sh
git clone git@github.com:statnet/Camp.git
```

Once you have cloned a repository once, you never need to clone it again (unless the files get deleted and you want to start over). To update a repository by pulling all the most recent changes, go to the directory in which the repository is located and the `pull` down the changes. For example:
```sh
cd ~/Camp
git pull
```

Still in the terminal window, in the `Camp` folder in your home directory, build the `mardham2` package:
```r
R CMD INSTALL mardham2/
```

Voila! Don't forget to `logout` of the build node once you are done building.
## Computing
### Computing on Hyak (Slurm Updated)
1. [Switching to Slurm](https://github.com/statnet/computing/wiki/Switching-to-Slurm)
2. [Loading R and R Packages](https://github.com/statnet/computing/wiki/build)
3. [Example Runfiles](https://github.com/statnet/computing/tree/master/slurmLite)
4. [Helpful aliases](https://github.com/statnet/computing/wiki/Helpful-alias-commands)
5. [Hyak wiki 1](https://wiki.cac.washington.edu/display/hyakusers/Hyak+mox+Overview)
6. [Hyak wiki 2](https://wiki.cac.washington.edu/display/hyakusers/Mox_scheduler)

### Other
1. [Rstudio Server on CSDE](https://github.com/statnet/computing/wiki/Rstudio-Server-on-CSDE)
2. [R Package Reproducibility and Reprex](https://github.com/statnet/computing/wiki/Useful-tips-for-package-development-and-reprex)
3. [Managing multiple local package versions](https://github.com/statnet/computing/wiki/Managing-multiple-local-package-versions-with-devtools::dev_mode)
4. [Quick way to update all local packages after R version bump](https://github.com/statnet/computing/wiki/Easy-way-to-re-install-all-packages-after-updating-R)

## EpiModel Lab - Onboarding
[About EpiModel](https://www.epimodel.org/)

### R Tutorials
1. [R Programming - Coursera](https://github.com/statnet/computing/wiki/R-Programming-Coursera-Class)
2. [Hadley Wickham - Advanced R](https://github.com/statnet/computing/wiki/Hadley-Wickham---Advanced-R)
3. [Hadley Wickham - R Packages](https://github.com/statnet/computing/wiki/Hadley-Wickham---R-Packages)

### Software and Configurations
1. [Required Software](https://github.com/statnet/computing/wiki/Software-Needed)
2. [Configuring RStudio for EpiModel Development](https://github.com/statnet/computing/wiki/Recommended-RStudio-Configurations-for-EpiModel-Development)
3. [Create a Github Personal Access Token](https://happygitwithr.com/github-pat.html)*

*Once you have your personal access token, from a console window you can type `usethis::edit_r_environ()` to open your .Renviron file.
Then add this line:  `GITHUB_PAT= pasteYourTokenHere`.  Note that .Renviron is just a text file, so you can edit it directly as well. 

### EpiModel Development with Github and Rstudio
1. [Guide to Github, RStudio, and Hyak](https://github.com/statnet/computing/wiki/Guide-to-Github,-RStudio,-and-Hyak)
2. [Working with Github Repositories](https://github.com/statnet/computing/wiki/Working-with-GitHub-Repositories)
3. [EpiModel Development Workflow](https://github.com/statnet/computing/wiki/EpiModel-Development-Workflow)
4. [Note Regarding R Build Issue Workaround](https://github.com/EpiModel/onboarding/wiki/R-Build-Workaround-for-Windows)

## Reproducible environments
1. [renv overview for local and Hyak use](https://github.com/statnet/computing/tree/master/reproducible_env)

## ergm Package Development with Github and (optionally) RStudio

1. [ergm Development Workflow](https://github.com/statnet/computing/wiki/ergm-development-workflow)
2. [Reverse Dependency checking with `revdepcheck`](https://github.com/statnet/computing/wiki/revdepcheck)

## Using Rpubs
1. [Fixing embedded link errors](https://github.com/statnet/computing/wiki/Embedded-URL-problems)
2. [Publishing existing html files to Rpubs](https://github.com/statnet/computing/wiki/Publish-existing-html-to-Rpubs)
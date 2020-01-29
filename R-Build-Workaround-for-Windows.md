From 9/20/2018:

There is a compatibility issue between R3.5 and RTools 3.5.1 experienced on Windows.

Here is a temporary workaround:

## 1. Install the below packages:
pkgbbuild

remotes

## 2. Run the following command:

pkgbuild::with_build_tools(remotes::install_github("statnet/network"))

pkgbuild::with_build_tools(remotes::install_github("statnet/statnet.common"))

pkgbuild::with_build_tools(remotes::install_github("statnet/ergm"))

pkgbuild::with_build_tools(remotes::install_github("statnet/tergm"))

## 3. Start a New Session in R

Session -> New Session

## 4. Install and Restart

Build -> Install and Restart

## NOTE: If issues are experienced with the ERGM package...

Go to EpiModel description file and under 'Imports:', change ergm "(>= 3.10)," to "(>= 3.9),".

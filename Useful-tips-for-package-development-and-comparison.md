We often want to benchmark updated packages with their predecessors.  It's useful to have multiple R libraries to hold the different versions, rather than repeatedly installing different versions into the default library.

A neat way to do this is to use `devtools::dev_mode`.  When activated, `dev_mode` creates a new library (default is "~/R-dev") for storing installed packages. The new library is automatically created when `dev_mode` is activated if it does not already exist. This allows you to test development packages in a sandbox, without interfering with the other packages you have installed.

## Installing packages from GitHub with `devtools`

The `devtools` documentation is typically terse.  Here's an example from my work, to install the `dev` branch of `ergm-private`:

```
library(devtools)
dev_mode()
remotes::install_github("statnet/ergm-private@dev")
dev_mode()
```
You can install multiple packages at once: `c("org/package1@version", "org/package2@version")`.  The default `version` is `master`.

When you enter `dev_mode`, you'll notice that the line prompt changes, and the path for installs is automatically
changed to `~/R-dev`:
```
> dev_mode()
Dev mode: ON
d>  getOption("devtools.path")
[1] "~/R-dev"
d> dev_mode()
Dev mode: OFF
>
```

## Loading a consistent set of packages

To ensure you load the `R-dev` versions first, consider changing your `.libPaths`.  On my windows machine, I use the following, which puts the `R-dev` folder in the first (default) position:
```
#Make ~/R-Dev 1st position in libPath
defaultPaths <- .libPaths()
devPath <- "~/R-dev"
.libPaths(c(devPath, defaultPaths))
.libPaths()
```

If you don't change the `.libPaths`, or if you want a specific combination of package versions, you will need to specify the library location, and load all of the dependencies in reverse order.  In my case, this would be:
```
# load in reverse order
library(network, lib.loc = "~/R-dev")
library(statnet.common, lib.loc = "~/R-dev")
library(ergm, lib.loc = "~/R-dev")
library(ergm.ego) #doesn't change
```

Finally, if you're running the package comparisons sequentially from a script/markdown file, you'll need to unload the first set of packages before you can load the next:
```
# detach CRAN packages
detach("package:ergm.ego", unload = TRUE)
detach("package:ergm", unload = TRUE)
detach("package:network", unload = TRUE)
detach("package:statnet.common", unload = TRUE)
```

## Checking what versions are installed

Always check after your install with `sessionInfo::package_info`.  Default is a long list of all packages and their dependencies, so I usually make some things explicit.

```
sessioninfo::package_info(pkgs = c("network", "networkDynamic", "statnet.common",
                                   "ergm", "tergm", "EpiModel", "EpiModelHPC",
                                   "tergmLite", "EpiABC", "EpiModelHIV",
                                   "ARTnetData", "ARTnet"), dependencies = FALSE)
```

## Caution: Package dependencies

If you're using `install_github`, you'll need to be careful about package dependencies.  In my example above, `ergm-private@dev` depends on updated versions of `network@master` and `statnet.common@master`.  

<hr>

For those dependencies to be *automatically* installed, the `DESCRIPTION` file in the `ergm-private` repo needs to include a line identifying the `remotes` to check.  

<hr>

Pavel has now included that line in all of the `statnet` package `DESCRIPTION` files:  [here is an example](https://github.com/statnet/ergm-private/blob/cf0a45a2b8107ba44a97d101bceba0bf35ac55a0/DESCRIPTION#L173-L174).

If dependencies are not named in the `DESCRIPTION` file, you'll need to `install_github` them explicitly.



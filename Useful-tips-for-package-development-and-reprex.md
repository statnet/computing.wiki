# 1. Comparing package versions

We often want to benchmark updated packages with their predecessors.  It's useful to have multiple R libraries to hold the different versions, rather than repeatedly installing different versions into the default library.

A neat way to do this is to use `devtools::dev_mode`.  When activated, `dev_mode` creates a new library (default is "~/R-dev") for storing installed packages. The new library is automatically created when `dev_mode` is activated if it does not already exist. This allows you to test development packages in a sandbox, without interfering with the other packages you have installed.

The `devtools` documentation is typically terse.  Here's an example from my work, to install the `dev` branch of `ergm-private`:

```
devtools::dev_mode()

remotes::install_github("statnet/ergm-private", 
                        ref = "dev",
                        upgrade = "ask")
```
The `upgrade = "ask"` is not required -- `"ask"` is the default, but I like to be sure, in case the default has been set to something else in your profile.

When you enter `dev_mode`, you'll notice that the line prompt changes:
```
> devtools::dev_mode()
Dev mode: ON
d>  getOption("devtools.path")
[1] "~/R-dev"
d> devtools::dev_mode(FALSE)
Dev mode: OFF
>
```
Also, note that you can specify the directory you want to use, which can be useful if you want to compare > 2 versions.  On my windows machine, I use the following (but you may have a different `.libPaths()` default so check before using):
```
my_dev <- paste0(.libPaths()[1], "/GitHubDev")
devtools::dev_mode(on = TRUE, path = my_dev)

```
FYI, if you're using `install_github`, you'll need to be careful about package dependencies.  In my example above, `ergm-private@dev` depends on updated versions of `network@master` and `statnet.common@master`.  For those dependencies to be *automatically* installed, the `DESCRIPTION` file in the `ergm-private` repo needs to include a line identifying the `remotes` to check.  Pavel has now included that line in the `statnet` package `DESCRIPTION` files:  [here is an example](https://github.com/statnet/ergm-private/blob/cf0a45a2b8107ba44a97d101bceba0bf35ac55a0/DESCRIPTION#L173-L174)

To load these packages you need to specify the library location, and (unless you have modified your `.libPath` search order) you need to load all of the dependencies in reverse order, since the non-dev packages are still in first position to be loaded.  In my case, this would be:
```
# make sure these are the DEV versions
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

# 2. Generating reprex with `ergms`

To debug someone else's `ergm` analysis, we often need access to the data they are using, as well as the script.  A very neat way to bundle all of this up is the `trace()` function.  Looking at the documentation for this function, I honestly don't know how Pavel figured out it could be used for this purpose.  So here is an example from a model we just debugged:
```
trace(ergm, quote(save(list=ls(), file="ergm_dump.rda")))

ego_inst <- rm_nas(all_ego_data$inst)
ego_wt_i <- dplyr::left_join(ego_inst$egos, WAwt, by = "ego.id")
ego_inst$egoWt <- ego_wt_i$weight

model_inst <- ego_inst ~ edges + 
  nodefactor("deg.main", levels = I(0)) +
  nodefactor("deg.casl", levels = I(0)) +
  nodefactor("risk.grp", levels = -5) +
  nodefactor("race", levels = -3) + 
  nodefactor("region", levels = -2) +
  nodematch("race", diff=TRUE) +
  absdiff("sqrt.age") +
  offset(nodematch("role.class", diff = TRUE, levels = 1:2))

inst_fit <- ergm.ego(model_inst,
                     offset.coef = rep(-Inf, 2),
                     control = control.ergm.ego(ppopsize=ppop))
```
 The trace function will quietly let you know it's working:
```
> trace(ergm, quote(save(list=ls(), file="ergm_dump.rda")))
Tracing function "ergm" in package "ergm"
[1] "ergm"
...
> inst_fit <- ergm.ego(model_inst,
+                      offset.coef = rep(-Inf, 2),
+                      control = control.ergm.ego(ppopsize=ppop)
+                      )
Constructing pseudopopulation network.
Note: Constructed network has size 14410, different from requested 15000. Estimation should not be meaningfully affected.
Tracing ergm(ergm.formula, target.stats = m, offset.coef = ergm.offset.coef,  .... on entry 
```
The code generates an Rdata file (`ergm_dump.rda`) that contains everything needed to reproduce the fit (which failed).  Used in this way, you don't need to turn the `trace` function off, it creates the file and it's done.  If you re-run the script, it will over-write the file.

The network data, which in this case originates with the restricted ARTnet dataset, is included in the `rda` file, _not as the original data_, but instead _as the initialized empty network object of size ppopsize, with the appropriate nodal attributes_.  This is great, because this empty network is shareable, while the original data are not.  The target stats contain the edge info needed for estimation.  And where is this network?  It is attached to the environment of the formula (as Pavel puts it, "formulas are devious").
```
> load("ergm_dump.rda")
> ls()
 [1] "constraints"     "control"         "estimate"       
 [4] "eval.loglik"     "formula"         "obs.constraints"
 [7] "offset.coef"     "reference"       "response"       
[10] "target.stats"    "verbose"        
> ls(environment(formula))
[1] "popnw"
> environment(formula)$popnw
 Network attributes:
  vertices = 14410 
  directed = FALSE 
  hyper = FALSE 
  loops = FALSE 
  multiple = FALSE 
  bipartite = FALSE 
  total edges= 0 
    missing edges= 0 
    non-missing edges= 0 

 Vertex attribute names: 
    .ego.ind age.grp deg.casl deg.main deg.tot diag.status ego.id race rate.oo.part region risk.grp role.class sqrt.age vertex.names 

No edge attributes
```
The `rda` object is quite small (for a network of size 14K, the `rda` file is < 200KB), and it can be zipped and attached to a GitHub issue, as it is [here](https://github.com/statnet/ergm-private/issues/283#issuecomment-581090071).

This is just *great*!
lib_loc <- "C:/Users/Martina Morris/Documents/R/win-library/3.6"  # modify with your old library path  
to_install <- unname(installed.packages(lib.loc = lib_loc)[, "Package"])  
to_install  
install.packages(pkgs = to_install)

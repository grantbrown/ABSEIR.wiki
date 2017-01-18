0. General Requirements
=========================

ABSEIR requires a recent version of 64 bit R (>3.0), in addition to several R packages. The following packages are prerequisites:

* Rcpp
* RcppEigen

These can be installed from within R by running:

    install.packages(c("Rcpp", "RcppEigen"))

In addition, if you would like to avoid running "R CMD INSTALL" manually, you will need to download the devtools package:

    install.packages("devtools")

Preparation for a submission to CRAN is in progress.  

1. Installation
====================
In general, installation should be very straightforward:

    library(devtools)
    install_git("https://github.com/grantbrown/ABSEIR.git")

If this doesn't work, please open an issue on the ABSEIR github page. 
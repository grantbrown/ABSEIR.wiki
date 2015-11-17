ABSEIR uses the [C++ Actor Framework](http://actor-framework.org/) via the [RcppCAF](https://github.com/grantbrown/RcppCAF) package to perform epidemic simulations in parallel. Installation instructions for RcppCAF are available [here](https://github.com/grantbrown/RcppCAF/wiki/Installation).

With RcppCAF and its prerequisites installed, ABSEIR may be installed using devtools:

    library(devtools)
    install_git("https://github.com/grantbrown/ABSEIR.git")

Alternatively, you can clone the repository yourself, and install it from the command line:

    R CMD INSTALL <name of ABSEIR folder>


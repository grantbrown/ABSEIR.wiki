0. General Requirements
=========================

ABSEIR requires a recent version of 64 bit R (>3.0), in addition to several R packages. The following packages are prerequisites:

* Rcpp
* RcppEigen

These can be installed from within R by running:

    install.packages(c("Rcpp", "RcppEigen"))

In addition, if you would like to avoid running "R CMD INSTALL" manually, you will need to download the devtools package:

    install.packages("devtools")

Once R version 3.3 is released, we will submit ABSEIR to CRAN in order to simplify this process. 

1. Windows
==========
Short Version
---------------
We've prepared a binary package for 64 bit versions of R for Windows, hosted in the [releases](https://github.com/grantbrown/releases) repository. For 64 bit R users on Windows platforms, this can be installed by running (in R):

    library(devtools)
    download.file("https://github.com/grantbrown/releases/raw/master/ABSEIR/ABSEIR_1.1.2.zip", destfile = "./ABSEIR.zip")
    RCMD("INSTALL", options="ABSEIR.zip", path = ".")

Long version
---------------
Compiling R packages for Windows operating systems requires the [Rtools](https://cran.r-project.org/bin/windows/Rtools/) software. ABSEIR relies on important features of C++11, which in turn require a recent version of the GNU compiler toolchain. Fortunately, in preparation for the transition to R version 3.3, the newest version of the Rtools software includes GCC 4.9.3. Unfortunately, until R version 3.3, this will not be the default. To compile ABSEIR from source on a Windows machine therefore requires that you do the following:

1. Install the latest version of the Rtools software (Rtools33)
2. Either during the installation, or after Rtools has been installed, modify your system path to point to the newest available GCC toolchain. 

This second step requires you to add the value "C:\Rtools\mingw_64\bin" to your system path in place of the default "C:\Rtools\gcc-4.6.3\bin" entry. The easiest way to modify these values is to use either the start menu (Windows 7) or the Metro launcher search box thing (Windows 8+) to search for "Edit the System Environment Variables". 

Once this is complete, you can install the prerequisite R packages (Rcpp/RcppEigen), and then install ABSEIR either from the command line, or by using the devtools package (as described below in the instructions for Linux machines)

This manual editing of the system path should, in principle, be something that we could avoid by using a configure.win file to select the correct toolchain. If you are a configure script wizard, or can point us to a package which successfully uses a configure.win or Makevars file to employ the mingw_64 toolchain, your help in this area would be appreciated. 

2. OSX
==========
I don't currently have access to a machine running OSX, so if you do and are interested in helping document the installation process, let me know by opening an issue.

3. Linux
==========

On most modern Linux systems, ABSEIR may be installed easily using devtools:

    library(devtools)
    install_git("https://github.com/grantbrown/ABSEIR.git")

This requires that you first install the Rcpp and RcppEigen packages. 

Alternatively, you can clone the repository yourself, and install it from the command line:

    R CMD INSTALL <name of ABSEIR folder>

If you run into problems during package compilation, you probably need to install a more recent version of the GNU compiler suite (>4.8). On Ubuntu 12.02 (one of the more common distributions using older software), this can be accomplished as follows:

    sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
    sudo apt-get update -qq -y
    sudo apt-get install -y gcc-4.8
    sudo apt-get install -y g++-4.8
    sudo apt-get install -y gfortran-4.8
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 50
    sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.8 50
    export CXX="g++-4.8" CC="gcc-4.8"


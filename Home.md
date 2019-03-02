
 _Note that these project web pages are based on Wiki, which allows users to modify the content to correct typos, add information, or share their experience and tips with other users.  You are welcome to contribute to these project web pages.  To edit these pages or submit a ticket you must first [register and login](http://www.coin-or.org/usingTrac.html)._


## Introduction

Clp (*C*oin-or *l*inear *p*rogramming) is an open-source linear programming solver written in C++. It is primarily meant to be used as a callable library, but a basic, stand-alone executable version is also available.  It is designed to find solutions of mathematical optimization problems of the from

min c^t^x

such that:
  row,,lower_bound,, <= Ax <= row,,upper_bound,,

  column,,lower_bound,, <= x <= column,,upper_bound,,

          

-------------


## !Background/Download


Clp is written in C++ and is released as open source code under the [Eclipse Public License (EPL)](http://www.opensource.org/licenses/eclipse-1.0).  It is available from the [COIN-OR initiative](http://www.coin-or.org/).  The code is written primarily by John J. Forrest, now retired from IBM Research. The project is currently managed by John Forrest, [Julian Hall](http://www.maths.ed.ac.uk/people/show/person/47), and the rest of the [Clp team](https://projects.coin-or.org/Clp/wiki/ClpTeam).

The latest stable version is ![](htdocs:Clp-latest-stable.png).

The latest release version is ![](htdocs:Clp-latest-release.png).

You can obtain the Clp source code either via subversion or in form of nightly generated tarballs.  The recommended method is to use subversion because it makes it easier to obtain updates. The following commands may be used to obtain and build Clp from the source code using subversion:
 1. `svn co https://projects.coin-or.org/svn/Clp/stable/1.16 coin-Clp`
 1. `cd coin-Clp`
 1. `./configure -C`
 1. `make`
 1. `make test`
 1. `make install`

Step 1 issues the subversion command to obtain the source code.  Alternatively one can obtain the source code from the [tarball directory](http://www.coin-or.org/download/source/Clp), and down loading a file of the form Clp_YYYYMMMDD.tgz.

Step 3 runs a configure script that generates the make file.

Step 4 builds the Clp library and executable program.

Step 5 builds and runs the Clp unit test program.

Step 6 Installs libraries, executables and header files in directories coin-Clp/lib, coin-Clp/bin and coin-Clp/include.

The [BuildTools](http://projects.coin-or.org/BuildTools/wiki) project has additional details on down loading, building, and installing.

The [MSVisualStudio](http://projects.coin-or.org/MSVisualStudio) project has information about building on Windows in the Microsoft Development Studio.

The [Binary](http://projects.coin-or.org/CoinBinary) project provides a downloadable binary distributions of Clp.

Clp is available in [Debian](http://packages.debian.org/search?searchon=sourcenames&keywords=clp) and [Ubuntu](https://launchpad.net/ubuntu/+source/clp).

----------


## Included Projects

If you download the Clp package, you get [these](https://projects.coin-or.org/Clp/browser/stable/1.15/Dependencies?format=raw) additional projects.

---------


## `Doxygen` Documentation

If you have `Doxygen` available, you can build the html documentation by typing

 `make doxydoc` 

in the directory
`coin-Clp`. Then open the file `coin-Clp/doxydoc/html/index.html` with a browser.
Note that this creates the documentation for the `Clp` 
package. If you
prefer to generate the documentation only for a subset 
of these projects, you can edit the file `coin-Clp/doxydoc/doxygen.conf` to exclude directories 
(using the `EXCLUDE` variable, for example).

If `Doxygen` is not available, you can use the link to the `Clp` html documentation listed below.

------------


## Documentation

 * [User's Guide](http://www.coin-or.org/Clp/userguide/index.html) ([single page format](http://www.coin-or.org/Clp/userguide/clpuserguide.html))
 * [Clp html documentation](http://www.coin-or.org/Doxygen/Clp/hierarchy.html)
 * [FAQ (Frequently Asked Questions)](./FAQ)
 * Source code [examples](../tree/master/trunk/Clp/examples)
 * [Success Stories](./SuccessStories)
 * [Clp Papers](./ClpPapers)
 * [R and CLP - a quick start](https://cran.r-project.org/web/packages/clpAPI/vignettes/clpAPI.pdf)
 * [Java and CLP - performs well](http://orinanobworld.blogspot.co.uk/2016/06/using-clp-with-java.html)

-------------


## Project Links

 * [COIN-OR Initiative](http://www.coin-or.org/)
 * [mailing list](http://list.coin-or.org/mailman/listinfo/clp)
 * [Report a bug](http://projects.coin-or.org/Clp/newticket)
 * [Matlab Interface + Windows x86 & x64 Interface Binaries (OPTI Toolbox)](http://www.i2c2.aut.ac.nz/Wiki/OPTI/)
 * [Julia interface](https://github.com/JuliaOpt/Clp.jl)


### Welcome to the JTIMLmaster wiki!

Package Installation:

1. Install R. R is required to use Rstudio (see next step). You can download the latest version for your operating system [here](https://cran.r-project.org/)
1. Install RStudio. It is the easiest way to use R on a Mac or a PC. You can download the latest version from [here](https://www.rstudio.com/products/rstudio/download/#download)
1. Once these are both installed, open RStudio and type the following into the prompt: ```install.packages("devtools")``` and hit enter. This will download and install an administrative package called [devtools](https://www.rstudio.com/products/rpackages/devtools/). This package will allow you to install other packages from GitHub directly.
1. After devtools (and any dependencies) has installed, type the following into the prompt: ```install_github("jjsayleraxio/JTIMLmaster")``` and hit enter. This command will pull the source files from this repository and install them, along with all dependencies, onto your computer.
1. Optional: once finished, you can now type ```library(JTIMLmaster)``` into the prompt to load this library and use its functions.

Enjoy!

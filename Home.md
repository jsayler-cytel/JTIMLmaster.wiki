## Welcome to the JTIMLmaster wiki!

### Package Installation:

1. __Install R__. R is required to use Rstudio (see next step). You can download the latest version for your operating system [here](https://cran.r-project.org/)
1. __Install RStudio__. It is the easiest way to use R on a Mac or a PC. You can download the latest version from [here](https://www.rstudio.com/products/rstudio/download/#download)
1. __Install devtools__. Once these are both installed, open RStudio and type the following into the prompt: ```install.packages("devtools")``` and hit enter. This will download and install an administrative package called [devtools](https://www.rstudio.com/products/rpackages/devtools/). This package will allow you to install other packages from GitHub directly.<br> __A note to Mac users:__ Before installing devtools on MacOS, you will need to open the Terminal app (⌘+Space and type Terminal), then type the following into the terminal:<br> ```xcode-select --install```
1. __Install JTIMLmaster__. After devtools (and any dependencies) has installed, type the following into the prompt: ```devtools::install_github("jjsayleraxio/JTIMLmaster")``` and hit enter. This command will pull the source files from this repository and install them, along with all dependencies, onto your computer.
1. __Optional__: once finished, you can now type ```library(JTIMLmaster)``` into the prompt to load this library and use its functions.

Enjoy!

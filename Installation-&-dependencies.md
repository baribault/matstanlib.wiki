**matstanlib** is designed to be used in conjunction with Stan and one of the MATLAB interfaces to Stan.

# Dependencies
As such, to use **matstanlib** you first must have a working installation of command-line Stan :
* CmdStan: https://mc-stan.org/users/interfaces/cmdstan.html

Please follow the installation instructions specific to your operating system, which are included in CmdStan's User's Guide. Then, follow the User's Guide instructions for the bernoulli example to verify that your installation is working.  

You should also have a recent version of MATLAB, including "stats toolbox":
* MATLAB R2020a or later
* MATLAB's Statistics and Machine Learning Toolbox

To check if stats toolbox is installed, at the MATLAB command line run: `help ksdenisty`. If MATLAB returns `ksdensity not found.`, then stats toolbox is not yet installed.

Finally, you will need one of the following MATLAB interfaces to Stan:
* MatlabStan: https://github.com/brian-lau/MatlabStan
    * Note: MatlabStan is not actively maintained, and requires editing to work correctly with recent releases of Stan.
* Trinity: https://github.com/joachimvandekerckhove/trinity
    * Note: Trinity is not actively maintained, but works without error with recent releases of Stan.

Please follow the installation instructions provided with your chosen interface.

### Current test environment
The current test & development environment for **matstanlib** is Ubuntu 20.04, MATLAB R2021a, CmdStan v2.26.1 and v2.27.0, and a fork of MATLABStan.  

# Installation
Simply clone (or download and unzip) the **matstanlib** repository to your machine, and add the absolute path to the **matstanlib** folder, including all subfolders, to MATLAB's search path:
```
addpath(genpath('/path/to/matstanlib'))
```
To ensure **matstanlib** is always available, add the above line (with a real path, of course) to your `startup.m` file.
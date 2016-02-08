Currently, to install **igatools** you need to compile it from its sources. Below there are some explanatory steps to guide you through the process.

> The library is developed and tested on Unix-like architectures (Linux, Mac OS X). The compilation and installation on Windows machines is not tested and is not supported by the **igatools** main developers.


In order to get, configure and compile the sources you need to have the following programs available in your system
+ git (type git --version)
+ cmake (type cmake --version)
+ a **modern** C++14 compiler (some notes about the compilers can be found [[here|Notes on compilers]])

In order to generate the documentation from the code, you need to have the following programs 
+ doxygen (type doxygen --version)
+ dot (type dot -V)

If you are a Linux user we assume you know how to install the appropriate packages for your distribution. As we have experienced more difficulties making it work on Mac OS, we provide some additional instruction in this case

Additionally, igatools relies on some libraries that also need to be available in your system. The main ones are listed below, in particular we provide additional instruction for installing Trilinos.
Intel Threading Building Blocks (TBB)
Boost
Trilinos (some installation instructions here)
For clarity we will assume that you will be installing igatools as a common user (as opposed to root) somewhere in your home directory. More precisely, we will use the following directory structure for the sources, build and install of the library and its related dependencies.
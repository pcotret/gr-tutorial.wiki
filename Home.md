This tutorial will present several custom blocks. Each one will be an exercise:

* **mysquare:** 1-input, 1-output. Performing a simple square operation.
* **mymultiply:** 2-input, 1-output. The output is the product of both inputs.
* **myadd:** 3-input, 1-output. The output is the sum of inputs.
* ***on the road to Python:** solution for the first exercise, in Python.

# List of packages to be installed
```bash
sudo apt install pkg-config doxygen swig cmake build-essential gnuradio gr-osmosdr gqrx-sdr rtl-sdr librtlsdr* hackrf libhackrf* uhd-host
```

# Creation of an OTT (Out-Of-Tree) module
Basically, an OTT module is a component that doesn't exist in a default GNURadio installation. It can be your own blocks or blocks made by someone else, downloaded from the web. A GNURadio module is a kind of library: it contains a list of blocks that can be used in a GRC schematic.

You won't be alone in this adventure. A tool called `gr_modtool` will help you with the most important operations needed to create a custom block. In order to create a custom block called `gr-tuto`, type the following command:

```bash
gr_modtool newmod tuto
```

It will create a folder called `gr-tuto` with several subfolders: apps, cmake, docs. Important ones are:

* lib: C++ code
* grc: GRC/XML files
* python: containing the... ...Python code

Please start with Exercise #1 in the menu on the right 😉 
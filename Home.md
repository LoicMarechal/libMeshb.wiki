# Prerequisites
A software to uncompress the ZIP file.
GCC C compiler and optionally F77 compiler for Fortran examples.
GNU make utility to build the examples.

# Download and build
First download the zip file that contains the whole package in the code section by clicking on the "clone or download" option and selecting the "Download ZIP" option afterward. You should now have a file names "libMeshb-master.zip" on your desktop.

Uncompress the zip with:  
`$ gunzip libMeshb-master.zip`

Now you may build the examples:  
`$ cd libMeshb-master/examples`  
`$ make`

Five executables should have been built:  
test_libmeshb  
test_libmeshb_f77  
test_libmeshb_block  
test_libmeshb_block_f77  
test_libmeshb_sol
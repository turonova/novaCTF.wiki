## Install & Dependencies

The program requires path to the include files from fftw3 as well as following fftw3 libraries:
fftw3 fftw3f

To compile the program you need to have GCC compiler version 4.9 or higher (the older version might compile the program but some issues with parameter handling and paths' specification were reported when using older compiler versions). 

To compile in release mode run:

`make includepath="path_to_fftw_include_files" libpath="path_to_fftw_libraries"`

Example:

`make includepath="/g/software/linux/pack/fftw-3.3.4/include" libpath="/g/software/linux/pack/fftw-3.3.4/lib /g/software/linux/pack/fftw-3.1.2/lib64"`

### Notes
* Typically both libraries should be in one folder and thus one library path should be sufficient.

* NovaCTF also requires standard libraries with the standard path being /usr/lib64 – if the libraries are elsewhere open makefile and change the path accordingly.
## Install & Dependencies

The program requires path to the include files from fftw3 as well as following fftw3 libraries:
fftw3 fftw3f

To compile the program in release mode run:

`make includepath="path_to_fftw_include_files" libpath="path_to_fftw_libraries"`

Example:

`make includepath="/g/software/linux/pack/fftw-3.3.4/include" libpath="/g/software/linux/pack/fftw-3.3.4/lib /g/software/linux/pack/fftw-3.1.2/lib64"`

Note #1: Typically both libraries should be in one folder and thus one library path should be sufficient.

Note #2: novaCTF also requires standard libraries with the standard path being /usr/lib64 – if the libraries are elsewhere open makefile and change the path on 10th line accordingly.
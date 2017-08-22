## CTF-Correction workflow overview
A brief overview of general CTF-correction pipeline. For details on how to run the following steps or parameter setup see section [Parameters](https://github.com/turonova/novaCTF/wiki/Parameters).


### 1. Generate defocus files:
* **Input:** One file with defocus values and defocus step size in nm.
* **Output:**  Number (N) of files with shifted defocus values (shifts correspond to chosen defocus step size)
		The output files have the same name as input file with number attached to the end:  
		_setfocus.txt -> setfocus.txt\_0 setfocus.txt\_1 … setfocus.txt\_(N-1)_  
		The files have the same formatting as the input file.

### Steps 2-4 have to be done for every defocus file generated in step 1:

### 2. CTF correction:
* **Input:**  Uncorrected tilt-series (does not have to be aligned) and one defocus file.
* **Output:**  Corrected tilt-series. Regardless of the input mode, the corrected tilt-series are stored in floats (i.e. mode 2). This is to avoid unnecessary conversions from integers to floats between individual algorithms as much as possible - CTF correction, filtering as well as the reconstruction routine are all done using float values.

### 3. Additional processing of tilt-series, i.e. alignment, gold bead removal, taper…

### 4. Filtering
* **Important:** Prior the filtering, the tilt-series has to be flipped:  
`clip flipyz input.ali output.ali`
* **Input:** Corrected tilt-series (have to be aligned and flipped at this point).
* **Output:**  Filtered tilt-series (in floats, i.e. in mode 2).


### 5. Reconstruction
* **Input:** All CTF-corrected, aligned and filtered tilt-series.  
Naming: _stack.ali\_0, stack.ali\_1 … stack.ali\_(N-1)_
* **Output:**  Final tomogram.


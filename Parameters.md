## Parameters

Most of the parameters used within NovaCTF are identical to those needed for corresponding functions in IMOD package (see parameters of [tilt](http://bio3d.colorado.edu/imod/doc/man/tilt.html), [newstack](http://bio3d.colorado.edu/imod/doc/man/newstack.html), [ctfphaseflip](http://bio3d.colorado.edu/imod/doc/man/ctfphaseflip.html) for details). Similar to IMOD, parameters can be passed on command line, using text file (similar or the same as IMOD’s tilt.com), or combination of both. In the latter case, the command line parameters have higher priority, i.e. you can override the parameters in tilt.com file by passing the same parameter on command line. Parameters listed in the following text show the minimal requirements for running given algorithms, more parameters can be used (see e.g. tilt parameters from IMOD) – the description will follow soon. The parameters that are not recognized by the algorithm are simply ignored.

The example setup files for each of the algorithms implemented within NovaCTF are provided in setup_examples folder.

Note that the parameters presented on this page (and also in the example setup files) are for **illustration purposes only** and you should always replace them by parameters that are specific to your data.

### 1. Generate defocus files

Required parameters:
<pre><code><b>Algorithm defocus</b>
InputProjections input_stack.st  
FULLIMAGE 464 464  
THICKNESS 140  
TILTFILE angles.tlt  
<b>SHIFT 0.0 0.0</b> 
CorrectionType phaseflip | multiplication  
DefocusFileFormat ctffind4 | imod  
DefocusFile defocus_file.txt  
PixelSize 0.135 (in nm)  
DefocusStep 15 (in nm)</code></pre>   

Optional parameters: 
<pre><code>CorrectAstigmatism 1 | 0   
DefocusShiftFile file_with_additional_defocus.txt</code></pre>


Run:  
```
./novaCTF -Algorithm defocus -InputProjections input_stack.st -FULLIMAGE 464,464 -THICKNESS 140 -TILTFILE angles.tlt -SHIFT 0.0,0.0 -CorrectionType phaseflip -DefocusFileFormat ctffind4 -CorrectAstigmatism 1 -DefocusFile defocus_file.txt -PixelSize 0.135 -DefocusStep 15 -DefocusShiftFile file_with_additional_defocus.txt
```
Or:  
```
./novaCTF -param setup_defocus.com
```

**Notes**
* The input tilt-series and volume dimensions are necessary to properly set up the geometry for creating defocus matrix. 
* The shift should be set to zero even if for reconstruction we want to shift the tomogram in z!!! We assume the defocus to be estimated at the center of mass which should correspond to the shifted tomogram and thus here the shift should be zero.
* For the specification on imod/ctffind4 formats see man pages of respective applications.
* Additional defocus shift is currently passed in a text file and is in voxels!!! If center of my tomogram in z is 70 (the tomogram thickness is 140 in voxels) and shift of -10 voxels is desired, the file with additional defocus will contain value 60.
* The defocus step algorithm takes positions of your tomogram corners and your highest tilt angle (either - or +) and rotate the positions to obtain the max and min values in z dimesnion (depth), this is what is called effective thickness of your tomogram/specimen. The space between min and max in Z is then sliced either by number of slices (specified by NumberOfInputStacks parameter) or by the defocus step (specified by DefocusStep parameter). The effective thickness of the tomogram can be different for each tomogram if the thickness is different or if the highest tilt angle is different. This means that if you specify the "slicing" using NumberOfInputStacks you will have the same amount of files but if your data differs in thickness or angles, each tomogram might then be corrected with different defocus step (and you will have to compute the defocus step yourself if you would like to know how big it is). It is thus better to use DefocusStep in the defocus step computation - based on your expected resolution you estimate what defocus step you should use (see the
simulation graph in the paper for more guidance on this). Each tomogram might then have different number of files generated but the defocus step will be same for each (later on you can keep using Defocus step or change to NumberOfInputStacks if you prefer that).
* **We expect the lines in the defocus files to correspond to the order of projections in sorted stack**, i.e. the first line in your defocus file should correspond to the first image in your input stack. This holds also for tilt angle files - the first line will be assigned to the first image in the input stack. The tilt angles in the IMOD defocus files are irrelevant for the algorithm (we do not need any tilt angle for CTF correction and also CTFFind4 does not take angles into account so the output files from it does not contain any tilt angle information). If the first angle in your tilt file corresponds to the first projection in the input stack and the first line of your defocus file also corresponds to the first projection, you do not have to worry about the angle or projection numbers in the defocus files (only defocus and astigmatism values are used). If it is however not the case you should sort your defocus files and tilt files to correspond line-wise to the order of images in your input stacks.
 
## 2. CTF Correction:

Required parameters:
<pre><code><b>Algorithm ctfCorrection</b>  
InputProjections input_stack.st  
DefocusFile defocus_file.txt_#n  
OutputFile corrected_stack.st_#n  
TILTFILE angles.tlt  
CorrectionType phaseflip | multiplication   
DefocusFileFormat ctffind4 | imod  
PixelSize 0.135 (in nm)  
AmplitudeContrast 0.07  
Cs 2.7  
Volt 300</code></pre>  
  
Optional parameters:   
<pre><code>CorrectAstigmatism 0 | 1</code></pre>

Run:  
```
./novaCTF -Algorithm ctfCorrection -InputProjections input_stack.st -OutputFile corrected_stack.st_#n -DefocusFile defocus_file.txt_#n -TILTFILE angles.tlt  -CorrectionType phaseflip -DefocusFileFormat ctffind4 -CorrectAstigmatism 1 -PixelSize 0.135 -AmplitudeContrast 0.07 -Cs 2.7 -Volt 300
```
Or:  
```
./novaCTF -param setup_ctfCorrection.com
```

**Notes**
* This has to be run on all input stacks – can be parallelized if necessary. One has to be careful with naming – the output stacks has to be numbered the same way as the defocus files generated in the previous step.

## 3. Additional processing
Before the filtering and reconstruction the stacks have to be at least aligned and flipped (i.e. before filtering using NovaCTF and reconstruction the XYZ orientation has to be changed to XZY):  
```
clip flipyz corrected_stack.ali_#n corrected_stack_flipped.ali_#n
```

## 4. Filtering

Required parameters:
<pre><code><b>Algorithm filterProjections</b>
InputProjections corrected_stack_flipped.ali_#n  
OutputFile filtered_stack.ali_#n  
TILTFILE angles.tlt  
StackOrientation xz</code></pre>   
  
Optional parameters:   
<pre><code>RADIAL 0.3 0.05</code></pre>   

Run:  
```
./novaCTF -Algorithm filterProjections -InputProjections corrected_stack_flipped.ali_#n -OutputFile filtered_stack.ali_#n -TILTFILE angles.tlt -StackOrientation xz -RADIAL 0.3,0.05
```

Or:  
```
./novaCTF -param setup_filter.com
```

**Notes**
* For meaning of RADIAL parameter see IMOD’s tilt man page.
* At the time we implemented novaCTF, IMOD was offering only radial filtering and so currently this is the only filtering option we provide. In IMOD version 4.9.2 and higher, there are more filters offered for reconstruction – if you want to use them, you can used IMOD directly to filter the input stacks, just bear in mind you have to keep the numbering convention and you have to have XZY orientation of your stacks before you proceed with reconstruction.
* The StackOrientation parameter specify the rotation of the input stack – since we flipped it before, we have to specify xz, the default value xy for a non-flipped stack. We can filter non-flipped stack as well and flip afterwards (for the reconstruction it has to be flipped) but that does not correspond to the IMOD way of filtering in the reconstruction process.
* **Update (26.10.2017)**: Added option FakeSIRTiterations (see IMOD's [tilt man page](http://bio3d.colorado.edu/imod/doc/man/tilt.html) for more information). This option can be used if visual appearance of tomograms is important - for that reason it makes sense to combine it with phase-flip type of CTF correction (multiplication tends to worsen tomograms' VISUAL quality).

## 5. Reconstruction

Required parameters:
<pre><code><b>Algorithm 3dctf</b>
InputProjections filtered_stack.ali (<b>no number here!!!</b>)  
OutputFile tomogram.rec  
TILTFILE angles.tlt  
THICKNESS 140  
FULLIMAGE 464 464  
SHIFT 0.0 -20.0  
PixelSize 0.135 (in nm)  
DefocusStep 15 (in nm) or NumberOfInputStacks N</code></pre>   

Optional parameters:   
<pre><code>Use3DCTF 0 | 1  (default is 1) </code></pre>

Run:  
```
./novaCTF -Algorithm 3dctf -InputProjections filtered_stack.ali -OutputFile tomogram.rec -TILTFILE angles.tlt -THICKNESS 140 -FULLIMAGE 464,464 -SHIFT 0.0,-20.0 -PixelSize 0.135 -DefocusStep 15
```

Or:  
```
./novaCTF –param setup_reconstruction.com
```


**Notes**
* If no 3D-CTF is desired, i.e. we have only one input stack, we set InputProjections to be its name and set Use3DCTF to 0. Otherwise, we put the base name without the number and without the underscore as InputProjections and the program will add the numbers automatically.
* The number of input stacks can be specified either in the same way as in the first step, i.e. by giving defocus step in nm, or since we already know how many tilt-series we have as NumberOfInputStacks. **In case DefocusStep is used for specification, PixelSize has to be specified as well!!!**
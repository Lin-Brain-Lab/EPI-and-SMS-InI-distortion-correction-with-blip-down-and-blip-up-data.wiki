Welcome to the Distortion correction with blipped up and blipped down data wiki!

# **EPI distortion correction through blipped up and down data**

## **1. Introduction**
The aim of this page is to demonstrate step-by-step how to use blipped up and blipped down image pairs to perform distortion correction of fMRI images.

For this purpose, available FSL tools, such as _fsleyes_, _topup_, and _applytopup_, will be employed. 
***

## **2. Data preparation**
The following data is required to be able to perform the distortion correction process successfully:

1. A single volume with the blipped down PE direction: _mb_run_1_acc.nii.gz_
1. A single volume with the blipped up PE direction: _mb_run_2_acc.nii.gz_
1. A text file containing some key acquisition parameters: _acqparams.txt_
***

## **3. Distortion correction**
### **3.1. Field map**
To extract the B<sub>0</sub> field map from the blipped up and down data, run the following command:

    topup --imain=merged data --datain=acqparams.txt --config=b02b0.cnf --out=fieldmap


***

## **4. References**
1. https://www.fmrib.ox.ac.uk/primers/intro_primer/ExBox20/IntroBox20.html
1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide
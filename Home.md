Welcome to the Distortion correction with blipped up and blipped down data wiki!

# **EPI distortion correction through blipped up and down data**

## **1. Introduction**
The aim of this page is to demonstrate step-by-step how to use blipped up and blipped down image pairs to perform distortion correction of fMRI images.

For this purpose, available FSL tools, such as _fsleyes_, _topup_, and _applytopup_, will be employed. 
***

## **2. Acquisition**
MBSIREPI pulse sequence was employed, for demonstration purposes, to acquire the required data with two phase encode directions (i.e. blipped up and down) on a healthy female volunteer. The figure depicts the timing diagram of the pulse sequence:


***

## **3. Required information**
The following data is required to be able to perform the distortion correction process successfully:

***

## **4. Distortion correction**
### **4.1. Field map**
To extract the B<sub>0</sub> field map from the blipped up and down data, run the following command:

    topup --imain=merged data --datain=acqparams.txt --config=b02b0.cnf --out=fieldmap


***

## **5. References**
1. https://www.fmrib.ox.ac.uk/primers/intro_primer/ExBox20/IntroBox20.html
1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide
Welcome to the Distortion correction with blipped up and blipped down data wiki!

# **EPI distortion correction using the blipped up and down data**

## **1. Introduction**
The aim of this page is to demonstrate how to use blipped up and blipped down image pairs to perform distortion correction of fMRI images using the available FSL tools, including _topup_, and _applytopup_. 

The required data, for the purpose of this page, were acquired using the MBSIREPI (i.e. SMS_lnl) pulse sequence.

***

## **2. Data preparation**
The following data is required to perform the distortion correction process successfully:

1. Image data acquired with the blipped down PE: _mb_run_1_acc.nii_
1. Image data acquired with the blipped up PE: _mb_run_2_acc.nii_
1. A text file containing some key acquisition parameters: _acqparams.txt_

To prepare the data: 

**Step 1:** Copy blipped up and down image data to the FSL directory, using the following command from the FSL directory:

    cp /source_directory/mb_run_1_acc.nii ./mb_run_1_acc.nii
    cp /source_directory/mb_run_2_acc.nii ./mb_run_2_acc.nii

**Step 2:** Merge the blipped up and down images together into a single 4D image, using the following command:

    fslmerge -t mb_run_acc.nii.gz mb_run_1_acc.nii mb_run_2_acc.nii
***

## **3. Distortion correction**
### **3.1. Field map**
To extract the B<sub>0</sub> field map from the blipped up and down data, run the following command:

    topup --imain=merged data --datain=acqparams.txt --config=b02b0.cnf --out=fieldmap


***

## **4. References**
1. https://www.fmrib.ox.ac.uk/primers/intro_primer/ExBox20/IntroBox20.html
1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide
1. https://pubmed.ncbi.nlm.nih.gov/29208906/
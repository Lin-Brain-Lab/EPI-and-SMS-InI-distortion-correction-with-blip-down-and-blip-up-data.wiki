Welcome to the Distortion correction with blipped down and blipped up data wiki!

# **EPI distortion correction using the blipped down and up data**

## **1. Introduction**
The aim of this page is to demonstrate how to use blipped down and blipped up image pairs to perform distortion correction of fMRI images using the available FSL tools, including _topup_, and _applytopup_. 

The required data, for the purpose of this page, were acquired using the MBSIREPI (i.e. SMS_lnl) pulse sequence.

***

## **2. Required data**
The following data is required to perform the distortion correction process successfully:

1. Image data acquired with the blipped down PE: _blip_down.nii_
1. Image data acquired with the blipped up PE: _blip_up.nii_
1. A text file containing some key acquisition parameters: _acqparams.txt_

The values in the _acqparams.txt_ file are in the form of:

`0 -1  0 0.0665`

`0 +1  0 0.0665`

Where, the first three columns specifies the direction of the phase encoding. The non-zero number in the second column means that PE was done along the y-direction, with a -1 meaning that k-space was traversed in the Anterior to Posterior direction (i.e. blipped down) and a +1 meaning that PE was traversed in the Posterior to Anterior direction (i.e. blipped up). The final column specifies the total readout time in seconds (i.e. the amount of time between the centre of the first and last echoes in k-space). The first row corresponds to _mb_run_1_acc.nii_ and the second row corresponds to _mb_run_2_acc.nii_.

***

## **3. Data preparation**
To prepare the data: 

**Step 1:** Copy all the data to the FSL directory, using the following command from the FSL directory:

    cp /PATH/mb_run_1_acc.nii ./blip_down.nii
    cp /PATH/mb_run_2_acc.nii ./blip_up.nii
    cp /PATH/acqparams.txt ./acqparams.txt

**Step 2:** Merge the blipped down and up images together into a single 4D image (in the same order as in the _acqparams.txt_ file), using:

    fslmerge -t blip_down_up.nii.gz blip_down.nii blip_up.nii
***

## **4. Distortion correction**
### **4.1. Field map**
To extract the B<sub>0</sub> field map from the blipped down and up data, in the FSL directory, run the following command:

    topup --imain= blip_down_up.nii.gz --datain=acqparams.txt --config=b02b0.cnf --out=topup_down_up

### **4.2 Resampling the image**
To use the field output by _topup _to resample the image and correct the distortion, we use _applytopup _. In the FSl directory, run the following command line:

    applytopup --imain=blip_down,blip_up --topup=topup_down_up --datain=acqparams.txt --inindex=1,2 --out=corrected

This will generate a file named corrected.nii.gz where both input images have been combined into a single distortion-corrected image.

***
## **5. In vivo example**

## **6. References**
1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/topup/TopupUsersGuide
1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide
1. https://www.fmrib.ox.ac.uk/primers/intro_primer/ExBox20/IntroBox20.html
1. https://pubmed.ncbi.nlm.nih.gov/29208906/
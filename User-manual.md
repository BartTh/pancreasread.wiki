The user manual consists of two parts, acquiring access to the virtual machine, converting a scan to the `.nii.gz` format and training a network from scratch

1.1 Connecting to the virtual machine (VM)
-----

In order to use the pancreatic analysis tool there are certain steps to be followed:

1. Use Google Chrome to continue the following steps

1. Login to the [google cloud platform](https://console.cloud.google.com/compute/) with the pancreasanalyse account 

1. Start the instance by clicking on the three vertical dots to the far right of the instance name 

1. Click the option `Begin` from the drop down menu that appears \
![](https://github.com/BartTh/pancreasread/blob/master/images/startInstanceBegin.png)

1. Wait for the virtual machine to be ready 

1. Connect to the virtual machine by clicking `SSH` \
![](https://github.com/BartTh/pancreasread/blob/master/images/sshConnect.png)

1. When the command line interface appears (linux) type the following: \
![](https://github.com/BartTh/pancreasread/blob/master/images/screenStart.png)

  > screen
8. Press spacebar to clear the screen help and type: \
![](https://github.com/BartTh/pancreasread/blob/master/images/gunicornStart.png)

  > cd flask_app; gunicorn -t 400 hello:app
9. Close the command line interface, confirm exit when prompt appears \
![](https://github.com/BartTh/pancreasread/blob/master/images/sshClose.png)

10. Navigate to the external IP address by **copying** the `external address` left of SSH mentioned in step 4  
![](https://github.com/BartTh/pancreasread/blob/master/images/ipConnect.png)

11. Upload a scan that has been converted to the `.nii.gz` format (section 1.2)
![](https://github.com/BartTh/pancreasread/blob/master/images/interfaceUpload.png)

12. When the upload is finished, press `Continue` to continue
![](https://github.com/BartTh/pancreasread/blob/master/images/interfaceUpload1.png)

13. Go back to the main page when the last line reads 'RETURN TO MAIN PAGE AND PRESS VIEW'
![](https://github.com/BartTh/pancreasread/blob/master/images/save%20stream.png)

14. Press 'view' to view the segmentation visualization and volume estimation (cm^3)
![](https://github.com/BartTh/pancreasread/blob/master/images/interfaceUpload2.png)

15. Adjust settings to preference
![](https://github.com/BartTh/pancreasread/blob/master/images/interfaceView.png)

16. **Stop the instance** by clicking on the three vertical dots to the far right of the instance name when finished, otherwise costs are calculated!

1.2 Convert the scans to .nii.gz
-----

Scans generated in the clinic are saved as DICOM files and contain personal patient data. This data can be stripped by converting it to the NifTi file format (.nii), resulting in just the pixel values with some data about spacial orientation. In order to enhance processing speed and data transfer, the files can be compressed to the gzip (.gz). A way to convert and compress simultaneously is by using the Matlab script developed by [Xiangrui Li](https://nl.mathworks.com/matlabcentral/fileexchange/42997-dicom-to-nifti-converter--nifti-tool-and-viewer). It is used in the following manner:

1. [Download](https://nl.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/42997/versions/92/download/zip) the Matlab DICOM to NifTi converter
1. Extract the file `dicm2nii.m` to a folder of choice and open it with Matlab
1. Run the file by pressing `F5` or by pressing the green `Run button`, when prompted click `Add to Path`
![](https://github.com/BartTh/pancreasread/blob/master/images/dicm2niiStart.png)
![](https://github.com/BartTh/pancreasread/blob/master/images/dicm2niiA2P.png)
1. Browse the folder (possibly containing sub folders with .dcm files) or files by means of the DICOM to NifTi converter that popped up
![](https://github.com/BartTh/pancreasread/blob/master/images/dicm2niiFolder.png)
1. Determine the output folder by pressing `Result folder`
![](https://github.com/BartTh/pancreasread/blob/master/images/dicm2niiResultFolder.png)
1. Select `.nii` as output format and tick `Compress` and `SPM 3D`
![](https://github.com/BartTh/pancreasread/blob/master/images/dicm2niiCompress.png)
1. In the preferences box tick the following: `Left-hand storage` and `Use parfor if needed`
1. When the form is filled out, press `Start conversion`
1. These files can then be uploaded to webpage under the static IP adress described in step 8. Of the previous section

1.3 Training the network from scratch
-----

When more data is available, the network can be retrained with this larger dataset in order to improve segmentation performance. This section describes how the data should be formatted and where it should be stored for training of the network. The newly acquired data (DICOM) can be processed to `.nii.gz` in a similar manner as processing new scans described in section 1.2. When the new data has been converted to `.nii.gz` the following steps are to be followed:

1. It is important that the new scans are ordered in a folder `scans` and `labels`, containing the scans and labels respectively. 

1. To get the new scans to the virtual machine, they first have to be uploaded to a [google cloud bucket](https://console.cloud.google.com/storage/browser/pancdata?project=pancreasanalysis). The easiest manner is to drag the files to the bucket. Continue when the upload is complete. \
![](https://github.com/BartTh/pancreasread/blob/master/images/uploadBucket.png)

1. Connect to the VM by following step 1 - 7 from section 1.1

1. When connected to the virtual machine by means of `screen` run the following commands to copy the data from the bucket to the VM:
> gsutil -m cp -r gs://pancdata/labels/ data/newData/; gsutil -m cp -r gs://pancdata/scans/ data/newData/ 

5. Both the scans and label files need specific names, scans are to be named `Scanxxxx.nii` and labels `Labelxxxx.nii`. A script to make this easier can be run by executing the following commands:
> cd data; nano renameFilesInFolder.py 

This will open the following python script:
![](https://github.com/BartTh/pancreasread/blob/master/images/renameFilesInFolder.png)

Depending on the names of the scans and labels alterations have to be made. In this example `Pancreas_PANCREAS_` will be changed to `Scan` in all of the filenames in the scan folder. I.E. `Pancreas_PANCREAS_0001.nii.gz` will be changed to `Scan0001.nii.gz`. `Pancreas_PANCREAS_0001seg.nii.gz` would be converted to Scan0001segs.nii.gz, because of the `"seg" : "segs"`. The same holds for changing of the label names, `Pancreas` is changed to `Label` and `seg` will be removed if this would appear in a filename. Remember that the correct filenames have to be in the format `Scan**xxxx**.nii` and `Label**xxxx**.nii` with **xxxx** as the patient number. The user can move with the arrow keys and type as normal, when finished press `Ctrl + X` to close and save. The user is prompted to store the changes, confirm with `y` and press `enter`.

![](https://github.com/BartTh/pancreasread/blob/master/images/renameFilesInFolderSave1.png)
![](https://github.com/BartTh/pancreasread/blob/master/images/renameFilesInFolderSave2.png)

6. When proper replacements of names have been entered, the script can be run by executing:
> python3 renameFilesInFolder.py 

7. To allow training of the network, the `.nii.gz` files have to be converted to `.npy`, this is achieved by running the following command:
> python3 nii2npy.py 

8. When conversion has finished, training of the network can commence. Primarily, tf-record files are created to guarantee efficient processing of data from the RAM to the GPU RAM. When this is finished, training will automatically start when running these commands:

> python3 ~/igor2/bin/cumed-build-tfrecords ~/data/newData/PANCREAS_metadata.json ~/results/tfrecords --dimension 16 64 64 --channel CT --num-instances 5000 --num-classes 2; python3 ~/igor2/bin/create-folds ~/results/tfrecords/metadata.json ~/results/tfrecords/metadata ~/results/antwoord/ --hyperparameters ~/data/cumed-hyperparameters.json --num-folds 5; python3 ~/igor2/bin/cumed-train ~/results/tfrecords/metadata.fold-01.json --save-interval 2000

9. Open a new screen window (`Ctrl + a`, then c) and run in the new window:
> tensorboard --logdir=~/results/antwoord/fold-01/tensorboard --port 6006

10. Navigate to the external ip-address:6006 (section 1.1, step 10, in this example `http://35.231.67.46:6006`) in the Google chrome browser to view the TensorBoard progress (can take a while, since the tf-record files from step 8 have to be created first).

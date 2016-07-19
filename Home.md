# CHOP-fMRU_Assistant Wiki

## Topics

1. [Getting Started](#getting-started)
2. [Configuring the Database](#configuring-the-database)
3. [Importing a Study](#importing-a-study)
4. [Changing to a Different Study](#changing-to-a-different-study)
5. [Deleting a Study](#deleting-a-study)
6. [Editing the Study](#editing-the-study)
7. [Converting CHOP-fMRU Output to DICOM Files](#converting-chop-fmru-output-to-dicom-files)

## Getting Started
To quickly get started with the application, simply [download this zip file](https://github.com/overtone1000/CHOP-fMRU_Assistant/raw/master/CHOP-fMRU_Assistant_Release.zip), which contains the current stable release version. Extract the folder to your file system and run the **CHOP-fMRU_Assistant** application.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/ApplicationExe.JPG)

## Configuring the Database
The program maintains a directory containing the various studies that are imported. This must be configured the first time the program is used by a user on a particular workstation. First, create a directory in your file system that will be dedicated to this purpose and change this setting by choosing _Settings_ from the menu.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/Main%20Form.JPG)

Select _Change Directory_.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/DirectorySelect1.JPG)

Select the directory that will contain the database and click _OK_.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/DirectorySelect2.JPG)

_Save_ the change.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/DirectorySelect3.JPG)

The program will organize the studies within this directory by patient and by accession number. In the example database below, there are two patients, each of which contains a study.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/DatabaseStructure.JPG)

The directory for each study contains an **input_files** directory, which contains the imported images. The **input_files** directory also contains an **excluded** directory. This is used when preparing the study for import into CHOP-fMRU and will contain portions of the study that do not need to be imported. The **output_files** directory will be used after functional analysis to prepare DICOM files for uploading to PACS.

## Importing a Study
Raw DICOM files must first be acquired from your PACS. While your imaging library may be able to perform this task for you, it is more convenient to configure a DICOM Network utility to download the files directly from PACS. We use the [Santec DICOM Viewer](http://www.santec.lu/project/dicom/download), a free tool. Your PACS administrator will need to assist you with its configuration.

To import a study into the database, open the _Study_ menu item and select _Import Study_. 

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/ImportStudy1.JPG)

Navigate to the directory containing the DICOM files and click _OK_. 

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/ImportStudy2.JPG)

**The import process can be time consuming, as all DICOM headers are fixed when imported.** Beware that the program will recursively add any DICOM study found in this directory. This means that if multiple studies are contained in one directory, even if they are contained in subdirectories, these will be imported into the database. Once finished, the last imported study will be selected. This can be seen in the status bar at the bottom of the main form.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/Main%20Form.JPG)

##Changing to a Different Study
To change to a different study within the database, open the _Study_ menu item and select _Change Study_. 

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/ChangeStudy1.JPG)

The studies are presented as a tree, with patient names as the roots and accession numbers as nodes. In this example, there is only one patient containing one study. Highlight the **accession number** of the desired study and click _OK_.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/ChangeStudy2.JPG)

##Deleting a Study
Simply change to the study of interest using the _Change Study_ dialog as above. Once the study that you wish to remove is listed in the status bar at the bottom of the main form, open the _Study_ menu item and select _Delete Study_. This will permanently delete the selected study from the database.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/DeleteStudy1.JPG)

##Editing the Study
The study can be edited to make importing into CHOP-fMRU feasible. Change to the study of interest using the _Change Study_ dialog as above. Then, click the _Study Editor_ button. The program will analyze all images for this study, which can be tracked with the progress bar at the bottom of the form. After processing is done, the Study Editor form will appear.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/Study%20Editor.JPG)

Different series in the study can be selected with the ComboBox in the top left. The series are listed based on their Series UIDs, which are normally hidden in a PACS environment. Selecting a series will show the series description underneath the ComboBox. The images for the study will be sorted by time and position and represented as a grid in the panel on the left. The selected image will be displayed on the right. The grid on the left can be navigated by clicking and using the arrow keys.

Series and images can be excluded, a useful tool to prepare the study for import into CHOP-fMRU. Excluded files are not deleted but are instead moved to the **exclude** directory within the **input_files** directory of the CHOP-fMRU_Assistant database. If you want to undo exclusion and reset the study to its original state, clicking _Restore excluded portions_ will move all files from the **exclude** directory back to the parent **input_files** directory.

CHOP-fMRU requires that only dynamic images be imported. Other series can be excluded by clicking the _Exclude series_ button. Do this until only dynamic images are left. The CHOP-fMRU creators also recommend high quality MIPs for inclusion, but we have not used these as the CHOP-fMRU will also generate MIPs from the individual dynamic images.

CHOP-fMRU also requires that the dynamic series be complete. That is, every slice position and every time within the square grid has an associated image. If there are missing images, the import will fail. This situation is represented in the grid of the Study Editor form with red cells.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/Study%20Editor2.JPG)

This problem can be addressed by excluding any slice positions or times from the study that do not contain enough members. Select the desired image and click _Exclude this time_ or _Exclude this position_, as desired.

CHOP-fMRU cannot handle an excessive number of images. This problem was encountered at our institution when the matrix size was set too large for a study. To address this, tools were also included to exclude images from before or after a certain time or slice position. The corresponding buttons are also available.

## Converting CHOP-fMRU Output to DICOM Files
Once the fMRU analysis has been completed, it may be desirable to upload images of the results to PACS. While the paid version of IDL can create DICOM files, the free version cannot. The results can be exported as image files, however, and CHOP-fMRU_Assistant can then create DICOM files. These can be uploaded to PACS and will show up as an additional series in the original study.

First, change the study as above to the study of interest. **This step is important, as the software will use the DICOM headers from the selected study to create new DICOM files. Choosing the wrong study in this step will cause the results to be associated with the _wrong_ patient.** Click the _Images to DICOM_ button. Navigate to the directory containing the images exported from CHOP-fMRU and select all images that will be published to PACS, by either holding the Ctrl key and selecting multiple items or by pressing Ctrl+A to select all items. Click _OK_.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/Images%20to%20DICOM.JPG)

The DICOM files will be created and stored in the **output_files** directory for the study in the database. Upload these files to your PACS using a DICOM network utility. Again, we use the [Santec DICOM Viewer](http://www.santec.lu/project/dicom/download) for this purpose.
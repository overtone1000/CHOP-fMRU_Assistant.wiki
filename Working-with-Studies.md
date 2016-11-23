## Importing a Study from PACS
The simplest way to use **CHOP-fMRU Assistant** is to enable its PACS network functionality to download from and upload to PACS directly. If you have not yet done so, follow [these instructions](https://github.com/overtone1000/CHOP-fMRU_Assistant/wiki/Network-Conigfuration) to configure the program for PACS communication. To download a study:

1. In the menu bar, select _Study -> Import from PACS_.
2. A new form will open. Enter the patient's name (lasttname,firstname) or MRN and click the _Query_ button.
3. Select the desired patient in the patient list. The study list will be populated.
4. Select the desired study in the study list. The series lies will be populated.
5. Select the desired series in the series list.
6. Click _Download_.
7. The status of the download from PACS will be shown in the bottom status bar. Once complete, this form will automatically close and the study will be imported into the **CHOP-fMRU Assistant** database.

## Importing a Study from the Local Drive
If you wish to import a study from your local hard drive or portable media:

1. In the menu bar, select _Study -> Import from local_.

![](https://github.com/overtone1000/CHOP-fMRU_Assistant/blob/master/wiki/images/ImportStudy1.JPG)

2. Navigate to the directory containing the DICOM files and click _OK_. 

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
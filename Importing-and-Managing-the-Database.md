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
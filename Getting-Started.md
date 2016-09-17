## .NET 4.5
If you don't have the .NET framework installed, please visit the [.NET download page](https://www.microsoft.com/net/download). You will need at least version 4.5 to run this software.

You should also install the following versions of the [Visual C++ Redistributable Package](https://www.microsoft.com/en-us/download/details.aspx?id=48145):
* Visual Studio 2015 64-bit
* Visual Studio 2013 64-bit
* Visual Studio 2010 64-bit
* Visual Studio 2008 64-bit
* Visual Studio 2005 64-bit

Some of these things may already be installed on your system. Check your installed program list to fill in the gaps.

## GDCM Runtime
Install the 64-bit Windows [GDCM Runtime](https://github.com/malaterre/GDCM/releases), version 2.6.5 (GDCM-2.6.5-Windows-x86_64.exe). Here is a [direct link](https://github.com/malaterre/GDCM/releases/download/v2.6.5/GDCM-2.6.5-Windows-x86_64.exe) to the installation file. When prompted during installation, be sure to add GDCM to the PATH. This will make it visible to the CHOP-fMRU_Assistant software.

## Downloading the Software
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
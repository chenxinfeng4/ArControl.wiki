![logo2](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/logo2.jpg)

ArControl provides application, the ArControl Recorder, for recording data. See the demo [Light_3 task](https://github.com/chenxinfeng4/ArControl/wiki/Example_Light3). The data file is saved in a subject-specific location, as a single ASCII format file. This data can easily be translated into a **Matlab** MAT-file.



## Data file location

Data files are located in `ARCONTROL_PATH/data/PROJECT_NAME/SUBJUECT_NAME/YYMMDDhhmmss.txt`.  

Take the figure below for example.  `chen` is the PROJECT_NAME. `subj_1` is the SUBJECT_NAME. `171007212558.txt` means 2017/10/07 21:25:58.

![choose3_datapath](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/choose3_datapath.png)

> A demo data file in *ARCONTROL_PATH/data/chen/subj_1/171007212558.txt*.



## Data file  format & convert to Matlab

The data file is an ASCII format file. Each record represents the `Begin` time and `Duration` time in millisecond. Take care that the configuration of [Record Levels](https://github.com/chenxinfeng4/ArControl/wiki/Record_Levels) has direct effects on the data content.

This data file can be converted into a Matlab MAT-file. The code file can be found in `RELEASE_PACKAGE/Covert2Matlab/BF_arc2mat.m`

![Data_file](https://raw.githubusercontent.com/wiki/chenxinfeng4/ArControl/images/Data_file.jpg)

> The format of the demo data file.
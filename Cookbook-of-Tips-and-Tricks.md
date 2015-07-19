# Tips and Tricks

###0) Some Instrument specific useful bash commands
#### For HCT HFOSC
To rename all the files without .fits extention to .fits

`find . ! -iname '*.fits' -iname '[wxyz]*' -exec mv {} {}.fits \;`


#### For IGO IFOSC
To uncompress all the .gz files

`find . -iname '*.gz' -exec gunzip -d {} \;`

To comment out all the Focus or Test images from the ObsLogofImages.txt file

`find . -name ObsLogofImages.txt -exec sed -i 's/^\([Tt]est\)/#\1/' {} \;`
`find . -name ObsLogofImages.txt -exec sed -i 's/^\([Ff]ocus\)/#\1/' {} \;`


###1) Save all the steps done in a reduction attempt###
Before you start reduction of a source. Run the script command as shown in the example below

`script LogOfMyReductionOfM31.txt`

This command will will save everything that is typed or printed in that terminal to the file  _LogOfMyReductionOfM31.txt_ while you are reducing data. At the end of reduction, press **Cntrl+D** to stop and exit the recording.

###2)  List all the observations done so far on a particular object###
Say, you are looking for a source with keyword M31 in it. 
After running the 0th step in the pipeline, it will create ObsLogofImages.txt log file in each directory.

Running all the following commands standing in directory containing all the night's raw data.

Following command will list details of all observations which has the keyword M31.

`grep M31 201*/ObsLogofImages.txt`

If you suspect, some nights the name used might be Andromeda instead of M31, you can combine all the keywords in grep as shown below.

`grep 'M31\|Andromeda' 201*/ObsLogofImages.txt`

Once, you have all the list related to observation of your source, one can use the power of pipes in gnu/linux to extract out the details just you want.

Some examples are given below.

* List directories containing M31 observations: `grep M31 201*/ObsLogofImages.txt | cut -b -8 | uniq`

* List directories containing M31 observations along with number of image frames in that night: `grep M31 201*/ObsLogofImages.txt | cut -b -8 | uniq -c`

* List only spectroscopy observations of M31: `grep M31 201*/ObsLogofImages.txt | grep ' Grism'`

* List only Imaging observations of M31: `grep M31 201*/ObsLogofImages.txt | grep -v ' Grism'`


###3) Continue the pipeline run, only on a subset of directories initially chosen###
Due to some evil reason, your script might have crashed while reducing some particular night's data.
You don't want to run all the successful runs upto that directory again, when you rerun the piepeline.

All you have to do is to backup the OUTPUTDIR/directories text file. And then remove the name of directories you don't want to run the pipeline.
After finishing the run on remaining directories, you can choose to restore the directories list.

Note: In last stage of Photometry pipeline (the last actual photometry part). You may want to choose at image level instead of directories. The file you have to backup and edit is OUTPUTDIR/Images4Photo.in file. 

###4) Some general tips which will help users ###
* If you know which frames are totally useless from your observation book written during night. After you get the data, simply prefix the line corresponding to those images in ObsLogofImages.txt with # to tell data pipeline to completely ignore those files.
* Set focus-follows-mouse  : This will make life a lot easier and will help to avoid many tiresome clicks while switching between windows. (this is especially difficult in OS X)
* Reduce all the data of one object spanning over many nights at a time. Pipeline is designed for that.
* Always download the latest nightly tarballs from github page. Updates are very frequent.

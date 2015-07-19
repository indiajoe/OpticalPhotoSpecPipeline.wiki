I presume you have already finished installing IRAF and required python modules. If not visit [Installation page](https://github.com/indiajoe/OpticalPhotoSpecPipeline/wiki/Installing-Pipeline-Requirements).

**Step one:** Download the latest version of optical data reduction pipeline from [nightly tarball](https://github.com/indiajoe/OpticalPhotoSpecPipeline/tarball/master).

Extract the downloaded file to some location.

**Step two:** Put all the raw data of different nights under some directory. You can name that directory whatever you want except same name as any of your night's data directory. For example let us call this directory _MotherDirectory/_. Before starting reduction you should have all the different night's data directories (Eg: _20140825/, 20140930/, 20141220/_) inside this _MotherDirectory/_.

**Step three :** Copy the ScriptSettings.conf file of your instrument (eg: ScriptSettingsHFOSC.conf) to some place. say inside _MotherDirectory/_ . You can rename that file to something which hint which source you are reducting. For example ScriptSettingsHFOSC_M31.conf.

**Step four :** Open the .conf file and edit the parameters in it. Parameters in it are self explanatory. 

**Step five (optional):** If you are doing spectroscopy. Extract the contents in data.tar.gz into the _MotherDirectory/_. They contain wavelength calibrated lamps.

**Step six :** cd to _MotherDirectory/_ in terminal. And run the ReduceData.py script with your edited .conf file as 1st argument.

**Step seven (optional):** If you want to discard some frames of a particular night open the ObsLogofImages.txt file inside that night's directory and prefix # to the line of that particular image. Don't worry if you don't know which frames to discard. You can do that while running the data reduction pipeline also.


That is all. See the [Cookbook of Tips and Tricks](https://github.com/indiajoe/OpticalPhotoSpecPipeline/wiki/Cookbook-of-Tips-and-Tricks) page from some useful tips and tricks.

To obtain enlightenment and become a Zen Master of data reduction pipeline. Read the source code :-)

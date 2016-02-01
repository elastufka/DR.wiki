Welcome to the DR wiki! Please direct any questions or report any problems with the code to elastufk@nrao.edu

## Contents:

* Python Setup
* List of programs
* How to use
   * Pre-imaging (NEW lbc=True option)
   * List imaging parameters
   * Script generator
   * Recreate weblog plots
   * Write select comments from the script to the README
   * Clean up directories
   * NEW! Staging data for visitors

### Python Setup:

(Bash) Open your .profile.personal and add this line:

    export PYTHONPATH=${PYTHONPATH}:/users/elastufk/Documents/Python/

### List of programs:

**casa_stuff.py**
Program to be run by subprocess for the script generator. Runs listobs and au.pickCellSize().

**checkvis.py**
Used to recreate weblog plots.

**checkvis_pythonic.py**
An attempt at a more pythonic version of the checkvis script. CASA hates it.

**cleanup**
Bash script to concat log files, remove .last files and core dumps, remove unnecessary backups

**comments.py**
Stores the comments that are in the imaging script template. Used by the script generator.

**get_asdmuid.py**
Modification to get_hierarchy_v3.py, used to get all ASDMs associated with a MOUS. Part of my first attempt at a staging-for-visitors program.

**get_hierarchy_v3.py**
Piece of DRM code I borrowed, used to generate the old assignment emails.

**list_imparameters.py**
Generates a text file of useful parameters for imaging. Primarily used by the script generator.

**mypre_imaging.py**
Does the pre imaging workflow process for both imaging and manual calibration assignments, along with some other bells and whistles.

**OT_info.py**
Gets XML trees from OT, as well as some other information - which science goal, directory path and file name, etc. Used by the script generator, list_imparameters, and pre-imaging script.

**project_info.py**
Gets information about an assignment. Used by the script generator, list_imparameters, and pre-imaging script.

**readme_comments.py**
Writes certain comments to the README based on section headers and comments starting with #R.

**script_generator.py**
Generates a custom scriptForImaging.py for both imaging and manual assignments.

**staging.py**
Copies and untars tar files from cycleN_release folders, downloads ASDMs, runs scriptForPI, and changes permissions

**static_commands.py**
Stores unchanging CASA commands used in the imaging script, eg. plotms, concat, clean.

## How to Use:

### Pre imaging workflow:

This takes care of all the directory setup, getting ASDMs, running the pipeline, etc that is described in [Cycle2ImagingWorkflow](https://safe.nrao.edu/wiki/bin/view/ALMA/NAASC/Cycle2ImagingWorkflow). It can be used for both imaging assignments and manual calibrations.

Start python or ipython

type: 

    mp.main()

or 

    execfile('mypre_imaging.py') 

You will be prompted to enter: 
* Project type (Imaging/Manual)
* lustre username or directory to create Reduce_XXXX directory in (ex. elastufk or /lustre/naasc/elastufk/Imaging)
* Paragraph form the SCOPS ticket describing project 
	ex:

	Project: 2013.1.00099.S

	GOUS: uid://A001/X122/X45

	MOUS: uid://A001/X122/X46

	SBName: NGC253_a_06_TE

	SBuid: uid://A001/X122/X33

	ASDMs: uid://A002/X98124f/X478d

* location and name of the OT file (ex. /lustre/naasc/elastufk/2013.1.0009
9.S_v2.aot). If you set the environment variable AOT, the program will check for this and use the location defined as the folder to search for .aot files.

For an imaging project, the following will be produced:
* Directory structure and all the data that belong there
* Pipeline-calibrated measurement set(s)
* README.header.txt file with most of the header fields filled out
* A custom imaging script in the calibrated/ directory

For a manual reduction, the following will be produced:
* Directory structure and all the data that belong there
* Calibration scripts for each ms
* README.header.txt file with most of the header fields filled out
* use lbc=True option to generate the calibration script with lbc=True
* Optional [not yet implemented] single run-through of the generated scripts and pdf of the visibilities

### Generating a text file of useful information for imaging:

In the top level of your reduction directory (eg. Reduce_00001), start python or ipython.

type: 

    import list_imparameters as li
    
    li.main('SB_name')

Optional parameters include the project path, eg li.main('SB_name', '/lustre/naasc/elastufk/Reduce_00001'). Just like with the script generator, if the .aot file is not in the Reduce_00001 directory, you will be prompted to enter the full path and file name for it. Entering li.main() will prompt you for the SB name, project directory, and if necessary the OT file.

Resulting output:

    The file imaging_parameters.txt is now in /lustre/naasc/elastufk/Reduce_00001/sg_ouss_id/group_ouss_id/member_ouss_id/calibrated

Since list_imparameters.py is now mostly used to generate parameters for use in the script generator, the output and formatting of imaging_parameters.txt may not be super beautiful.

### Running the script generator:
_Warning: this is still undergoing testing and not to be relied upon 100% for information during your project! Make sure to double-check everything with the OT._

CASA version is at https://github.com/elastufka/Script-Generator/tree/CASA . It works (finally) and is faster.

Start python or ipython. Go to the directory where you are doing your data reduction, ex. /lustre/naasc/elastutfk/Reduce_00001 or /lustre/naasc/elastufk/2013.1.00001.blah.blah-analysis

type: 

    import script_generator as sg
    sg.generate('name_of_your_SB')

The SB name should be exactly as it appears on your SCOPS or NADR ticket. The script will search for your data directory structure beginning in the present working directory. Optional arguments include the reduction directory, eg sg.generate('NGC6357__a_03_7M','/lustre/naasc/elastufk/Reduce_00001') . The directory is the top level of where your ms's are stored - for imaging, the folder above sg_ouss_id/ and for manual calibration, the folder above Imaging/ , Combination/, and Calibrated_XXX . If you want to turn off the comments to the data reducer, use 

    sg.generate('NGC6357__a_03_7M','/lustre/naasc/elastufk/Reduce_00001', comments= False)

If the ALMA OT file (ex. 2013.1.00001.S_v1.aot) is not in the project directory (ex. Reduce_00001), you will be prompted to enter the complete path and file name of the .aot file. 

If this is a manual calibration assignment, _only run the script generator after the ms.split.cal or calibrated.ms is in the Imaging/ directory_. You may be prompted to enter the MOUS code, again exactly as it appears on the SCOPS or NADR ticket.

After running successfully (hopefully!), Python will output:

    Your custom scriptForImaging.py is in /lustre/naasc/elastufk/
    Reduce_00001/sg_ouss_id/group_ouss_id/member_ouss_id/calibrated

Open up the script and let me know if anything needs to be fixed or was generated incorrectly!

## Recreating weblog plots

This is especially useful if you're doing a manual calibration. Must have the *.ms.split.cal file in the current working directory.

This script is run in CASA. CASA 4.4 has a bug where the plots will hang, so use a different version. 4.3.1, 4.2.2, and any 4.5 version work just fine.

Because CASA doesn't play well with Python, you'll either need a copy of checkvis.py in your own directory or you'll have to include the full path. Sorry :(

type:

    execfile('/users/elastufk/Documents/Python/checkvis.py')

You will be prompted to choose which plots to make.

## Writing the README

I hate writing the README. This searches scriptForImaging.py for relevant section headers and comments starting with #R. It writes relevant comments to the README, then replaces #R with just #, and also strips the instructions starting with #>>> at the same time.

Some designated keywords will output certain sentences to the README. They are:
* FLAGREASON
    * ex: #R FLAGREASON atmospheric lines
    * prints "Select channels in the continuum were flagged due to atmospheric lines." to the README. The final comment left in the script will be # atmospheric lines
* QA2_SEMIPASS
    * ex: #R QA2_SEMIPASS
    * prints "This project was declared QA2 SEMIPASS, meaning that it did not meet the PI requested performance parameters but is being delivered anyway. The reason for the early delivery is [insert reason here]." The comment will be deleted from the final script. It's best to put this near the end of the script so it will be at the end of the README.
* DR_LIMITED
    * ex: #R DR_LIMITED
    * prints "The image is dynamic range limited , meaning that [whatever it means]." The comment will be deleted from the final script. It's best to put this near the end of the script so it will be at the end of the README.

Comments including the word 'rms' will be treated as if they follow clean commands and have this format: #R 1000, rms .2 mJy
   where the number is the number of clean iterations. 

This should be executed either in your 'calibrated' or 'Imaging' directory, in python or ipython.

Example usage:

    import readme_comments as rc
    rc.readme_comments()

Example output:

_The data was calibrated using the pipeline version [insert version here]. Additional flagging was necessary because of [reason]. These flagging commands, in scriptForFluxCalibration.py, were executed before the rest of the imaging process. Select channels in the continuum were flagged due to  science spectral line. The image was made using 'briggs' weighting with a robustness of 0.5. The continuum image had a rms of .297 mJy after 1200 iterations clean iterations. Continuum image SNR 88, try selfcal. The continuum was bright enough to attempt self-calibration. The final image had a rms of.15 mJy after 1500 clean iterations. The CO_v_0_3_2 line was imaged with a velocity width of 200.0m/s. It had  a rms of 12.5 mJy after 100 clean iterations.The HCO__v_0_4_3 line was imaged with a velocity width of 200.0m/s. It had a rms of 14.1 mJy after no iterations clean iterations._

Things to note: 
* The script will be read top to bottom, so comments will appear in the order in which they apper. That's why addding '#R Continuum image SNR 88, try selfcal' after the continuum clean() command inserts that sentence between the continuum rms and the default 'selfcal section was present' sentence. 
* The comment '#R no iterations, rms 14.1 mJy' gets turned into _It had a rms of 14.1 mJy after no iterations clean iterations._ because the code is expecting a number there. 
* This works best with scripts generated using the script generator. These have the velocity parameters start, nchan, width, etc above each line image command. 

Unfortunately, you will still need to edit the README after you run the script, if only to make it more readable.

Coming soon .... printing out beam sizes for each image so you don't have to do that either. Although that will unfortunately mean running things in CASA.

## Clean up directories

In each directory you wish to clean, type this into a bash shell:

    /users/elastufk/Documents/Python/cleanup

Or make a local copy or alias with a path name that's easier for you to remember.

## Staging data for visitors

Wherever you want on a cvpost node:

    import staging
    staging.staging('your_project_number', 'observer_account_name')

ex: staging.staging('2013.1.00229.S', 'cv-8708')

This will get the relevant tar files from the cycleN_release folders and untar them, download all the ASDMs associated with the processed MOUSs' of the project and run scriptForPI on them. It will also change the permissions on the directories. 
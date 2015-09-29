Welcome to the DR wiki!

## Contents:

* Python Setup
* List of programs
* How to use
   * Pre-imaging
   * Script generator
   * Recreate weblog plots

### Python Setup:

(Bash) Open your .profile.personal and add this line:

    export PYTHONPATH=${PYTHONPATH}:/users/elastufk/Documents/Python/DR

For programs that run in CASA, add these lines to your init.py:

    sys.path.append("/users/elastufk/Documents/Python/DR/")
    import script_generator as sg
    import mypre_imaging as mp
    import checkvis

### List of programs:

## How to Use:

### Running the script generator by itself:

Start python or ipython

type: 

    import script_generator as sg
    sg.generate('SB_Name')

The SB name should be exactly as it appears on your SCOPS or NADR ticket. The script will search for your data directory structure beginning in the present working directory. Optional arguments include the reduction directory, eg sg.generate('NGC6357__a_03_7M','/lustre/naasc/elastufk/Reduce_00001') . The directory is the top level of where your ms's are stored - for imaging, the folder above sg_ouss_id/ and for manual calibration, the folder above Imaging/ , Combination/, and Calibrated_XXX . If you want to turn off the comments to the data reducer, use sg.generate('NGC6357__a_03_7M','/lustre/naasc/elastufk/Reduce_00001', comments= False)

If the ALMA OT file (ex. 2013.1.00001.S_v1.aot) is not in the project directory (ex. Reduce_00001), you will be prompted to enter the complete path and file name of the .aot file. 

If this is a manual calibration assignment, you may be prompted to enter the MOUS code, again exactly as it appears on the SCOPS or NADR ticket.

After running successfully (hopefully!), Python will output:

    Your custom scriptForImaging.py is in /lustre/naasc/elastufk/
    Reduce_00001/sg_ouss_id/group_ouss_id/member_ouss_id/calibrated

Open up the script and let me know if anything needs to be fixed or was generated incorrectly!


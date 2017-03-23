STEP 2) Run [sampleAerielleVideoDemo.m](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/sampleAerielleVideoDemo.m)

This script performs several initialization steps needed before the bulk processing of the movie frames can occur.

The code first calls the m-file [demoInputFile.m](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/demoInputFile.m) (which should have been edited in STEP 1). 

The script calls the function [makeUAVPn.m] (https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/makeUAVPn.m) which will allow the user to select both the directory of where the Results will be saved and the directory of where the movie frames are located.

Then, sampleAerielleVideoDemo.m creates the cx output directory (if not already existing), initializes the instruments, creates the stack structure, and finds all of the frames. After the initialization steps are complete, sampleAerielleVideoDemo.m initiates [processing of the first frame](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/wiki/First-Frame-Processing). 

Next: [First Frame Processing](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/wiki/First-Frame-Processing) 


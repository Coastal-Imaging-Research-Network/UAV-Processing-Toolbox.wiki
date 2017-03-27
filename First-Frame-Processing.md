STEP 3) Select GCPs

If this is the first time processing this video (i.e. there is no pre-existing metadata file in cx), initialization is done by the function [initUAVAnalysis.m](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/initUAVAnalysis.m), which is called within sampleAerielleVideoDemo.m. All the possible GCPs, their names and locations, are included in the [demoGCPFile.mat](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/demoGCPFile.mat) file.

A) The script will display the first the image. Digitize the GCPs in the image by clicking on each of them in the order as presented by the script. The GCPs that will be used in this Demo are labeled in Figure 1.

The code will then solve for the geometry of the first frame. Figure 1 shows the demo example with a good fit (comparing clicked green symbols to red best fit locations). NOTE - the GCPs must be clicked in the right order as denoted in the Matlab command window and their labels in Figure 1.

B) Identify a number of visual reference points that can used to correct wander in the view of subsequent frames. The selection order of these reference points does not matter. 

GCPs are often very small (e.g., Pier1 in the demo list, which is a tiny white dot), so are not appropriate for automated recognition. Instead the user should identify a number of features in the image that are brighter than their surroundings (darker reference points could also be implemented later).  

At least 4 points should be specified for a 6 DOF solution (3 MAY work).  The user digitizes a small box surrounding the feature by clicking a top-left then a bottom-right location (see example white square in Figure 1).  

A new window then shows the selected region in false color (left panel, Figure 2) so that the user can specify an intensity level that will separate the bright target from the background, in this case 210 works well.  The right panel then shows a binary image based on the threshold, in this case showing only the white parts of the target.  A white symbol shows the center of mass (COM) of the selected area and is used as the center location of the reference point.    


![Figure 1](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/manual/fig1a.png)  

_Figure 1.  First frame of demo video showing the identified gcps (green asterisks show the five locations clicked by the user – gcps [1 2 3 6 7] in inputs.gcpList) and the best fit locations from the fit (red circles).  The first gcp (seaward on the pier) is a tiny white point that is hard to see.  The white square surrounding the bottom gcp indicates the selected sampling region for the automatic reference point search for this target (Figure 2)._  
  
NOTES – it is not important that the thresholded shape looks symmetric like this case, only that the chosen threshold isolates some feature repeatedly, for example not including occasional bits of bright surrounding background.  Also, the first reference point should be chosen as the one that is best isolated from background clutter and it should have a border that is large enough to allow for expected inter-frame movement.  In this case, the bottom left gcp happens to be a very identifiable target, but it could be any white feature, usually not a measured control point.  The algorithm first looks for the new location (COM, or Center Of Mass) of the first reference point, then adjusts its search for the other points based on the first point displacement.  Thus, other reference points can (and probably should) have much smaller bounding boxes.  For example, I used the inner two gcps on the pier but had to keep the bounding boxes small to avoid including background white breakers.  The white sign at x = 3400, y = 1850 would also be a good target.  Reference points have virtual world locations assigned to them based on the inputs.zRefs vertical value and are subsequently treated as recognizable gcps.  Note that the reference points should not lie along a single line (a problem often for beaches) unless the roll and/or camera position are declared known.  The user should also be careful to not choose a reference point that might drift out of view due to aircraft drift.  
  
![Figure 2](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/manual/fig2.png)  

_Figure 2.  Left) False color blow up of the reference point selected in Figure 1 as the white box.  Right)  Thresholded version of the left panel.  The small white symbol shows the center of mass of the selected pixels, a very accurate measure of the features location that is used for automatic co-registration of later images._  
  
The final step of the initialization phase is to fill in the pixels of the pixels instruments and display them in a figure as a final check that the collection has come out the way that the user had hoped (Figure 3).  If this is not true the user should terminate with a control-C and adjust accordingly.  At this point, the initial metadata file is saved to disk.  

![Figure 3](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/blob/master/manual/fig3.png)  
  
_Figure 3.  Sampling array for demo data.  The five alongshore-oriented lines are the vBar arrays while the two cross-shore lines are for runup.  The regular matrix is for cBathy.  The short cross-shore line by the pier is designed to sample a pier leg so that residual vertical motion of the stabilized images can be detected (there is a similar alongshore line offshore that is less clear)._  

Next: [Remaining frame analysis](https://github.com/Coastal-Imaging-Research-Network/UAV-Processing-Codes/wiki/Remaining-Frame-Analysis)

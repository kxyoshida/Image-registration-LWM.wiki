!Introduction
-In the protocol of image registration described by Churchman and Spudich (2012), a pair of images of fluorescent beads as fiducial markers in each emission channel were obtained and they were least-squares fit with 2d Gaussian functions for their positions to be determined at subdiffraction scale. The obtained set of control points were then used to calculate a local weighted mean mapping (Goshtasby 1988). In this calculation, for each control points, a set of the nearest (at least six) control points were selected, and the corresponding second-order polynomials were found by the least-squares method. These polynomials were combined in a weighted sum to be used in the transformation of the image with the weights defined by the largest radial distance from the chosen control point to the associated surrounding control points.
-Churchman and Spudich (2012) suggested the use of MATLAB "cp2tform" function for Goshtasby's transform. Although the MATLAB function is reliable, I found technical limitations especially in applying it to the image stack in my local working environment based on ImageJ. Therefore I decided to write a set of programs implementing the same algorithm on my own. 
-My image registration workflow consists of a set of tiny programs, each of which is either ImageJ built-in functions, ImageJ macro, manual checking on Excel, python script, or ImageJ plugin. Because they were separated programs, each of the steps could be easily replaced with improved version or other programs.
-The outline of the workflow is as follows:
-#Prepare the paired images of fiducial markers –– determine the ROI for the image registration. (It is important to align the image as close as possible to facilitate the manual pairing of the control points in the later step.)
-#À trous wavelet filtering of the marker images to extract the spot images.
-#Making the list of the peak positions of the spots.
-#Refine the spot positions to the sub-pixel accuracy. (I estimated the centroid positions of the filtered spots instead of 2d Gaussian fitting. This is more robust and produces similarly accurate results for many control points.)
-#Manually check the list in Excel and make a pair of the control points.
-#Calculate the local weighted mean mapping function from the table of the control points. (This is a python script that exports the coefficients to be used in the following image transform in ImageJ.)
-#Transform the target image to the original coordinate using the coefficients calculated in the previous step.
-#-First check the mapping by applying the transform to the (wavelet-filtered) image of control points themselves. 

!How to use the programs:
What you need:
-ImageJ macro file "smFRETAnalysis.ijm" –– which summarises the macro functions to be used in the following sequence of image registration.
-"Spot_Extraction_Filter.java" –– an ImageJ plugin coding À Trous wavelet filter. You need to compile the plugin. *https://github.com/kxyoshida/Spot-Extraction-Filter* Require compiling on ImageJ.
-"findLWM.py" –– a python 2.7 script to calculate the mapping coefficient for the succeeding image transformation. Requires numpy and scipy.
-"Interpolate_LWM.java" –– an ImageJ plugin for the image transformation based on the obtained mapping coefficients.
Fix the ROIs for G and R channels.
#Save the selection as "AlignG.roi" and "AlignR.roi" in the working directory for later convenience.
Make a table for paired images of fiducial markers.
#"Crop to 2 channels". Crop the images in AlignG.roi and AlignR.roi.
#For each channel image, run A-trous decomposition filter.
#Process>Find Maxima... Point Selection. Exclude edge maxima. Set the Noise tolerance as appropriate.
#Run "Disassemble multi-point selection" macro. Save the RoiManager. After "Deselect", More>Save...
#Run "ROIManager2ResultsTable" macro.
#Against the filtered image, run "Polish Spots against AD files" macro. Save the Results Table.
#Open the results tables in Excel and align the paired positions. Eliminate the orphan points.
#Leave the columns of cx and cy, left and right as target and origin, respectively and save the table as tab-limited text file without header.
#Run "python findLWM.py (input) (output)" and obtain the coefficients table. 
#In ImageJ, import the coefficient table as a Results Table and run "Interpolate_LWM" plugin.

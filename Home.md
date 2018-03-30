# Introduction
* In the protocol of image registration described by Churchman and Spudich (2012), a pair of images of fluorescent beads as fiducial markers in each emission channel were obtained and they were least-squares fit with 2d Gaussian functions for their positions to be determined at subdiffraction scale. The obtained set of control points were then used to calculate a local weighted mean mapping (Goshtasby 1988). In this calculation, for each control points, a set of the nearest (at least six) control points were selected, and the corresponding second-order polynomials were found by the least-squares method. These polynomials were combined in a weighted sum to be used in the transformation of the image with the weights defined by the largest radial distance from the chosen control point to the associated surrounding control points.
* Churchman and Spudich (2012) suggested the use of MATLAB "cp2tform" function for Goshtasby's transform. Although the MATLAB function is reliable, I found technical limitations especially in applying it to the image stack in my local working environment based on ImageJ. Therefore I decided to write a set of programs implementing the same algorithm on my own. 
* My image registration workflow consists of a set of tiny programs, each of which is either ImageJ built-in functions, ImageJ macro, manual checking on Excel, python script, or ImageJ plugin. Because they were separated programs, each of the steps could be easily replaced with improved version or other programs.
* The outline of the workflow is as follows:
1. Prepare the paired images of fiducial markers –– determine the ROI for the image registration. (It is important to align the image as close as possible to facilitate the manual pairing of the control points in the later step.)
2. À trous wavelet filtering of the marker images to extract the spot images.
3. Making the list of the peak positions of the spots.
4. Refine the spot positions to the sub-pixel accuracy. (I estimated the centroid positions of the filtered spots instead of 2d Gaussian fitting. This is more robust and produces similarly accurate results for many control points.)
5. Manually check the list in Excel and make a pair of the control points.
6. Calculate the local weighted mean mapping function from the table of the control points. (This is a python script that exports the coefficients to be used in the following image transform in ImageJ.)
7. Transform the target image to the original coordinate using the coefficients calculated in the previous step.
* First check the mapping by applying the transform to the (wavelet-filtered) image of control points themselves. 

# How to use the programs (illustration with the files in Example folder):
![Before registration](https://github.com/kxyoshida/Image-registration-LWM/blob/master/Example1/CompositeBefore.jpg?raw=true) 
![After registration](https://github.com/kxyoshida/Image-registration-LWM/blob/master/Example1/CompositeAfter.jpg?raw=true)
## What you need:
* ImageJ macro file "ImageRegistrationLWM.ijm" –– which summarises the macro functions to be used in the following sequence of image registration.
* "Spot_Extraction_Filter.java" –– an ImageJ plugin coding À Trous wavelet filter. You need to compile the plugin. *https://github.com/kxyoshida/Spot-Extraction-Filter* Require compiling on ImageJ.
* "findLWM.py" –– a python 2.7 script to calculate the mapping coefficient for the succeeding image transformation. Requires numpy and scipy.
* "Interpolate_LWM.java" –– an ImageJ plugin for the image transformation based on the obtained mapping coefficients.
## Fix the ROIs for G and R channels.
## Make a table for paired images of fiducial markers.
1. Open the pair of images ("ImageG.tif" and "ImageR.tif", should be the same pixel size) in ImageJ. If you make a composite image by combining these images, you will notice the difference in the positions of the spots (the _left_ image shown above).
2. Run "Spot extraction filter" plugin against each image to obtain "ImageG_ad.tif" and "ImageR_ad.tif".
3. Activate "ImageG_ad.tif", "Process>Find Maxima..." selecting "Point Selection" and checking "Exclude edge maxima". Set the Noise tolerance as appropriate (10.0 in case of the given examples).  
4. Run "Disassemble multi-point selection" macro, producing the associated file "RoiSetG.zip". To save the RoiManager, after "Deselect", More>Save...
5. Run "ROIManager2ResultsTable" macro.
6. Against the filtered image "ImageG_ad.tif", run "Polish Spots against AD files" macro. New columns "cx", "cy", and "intensity" will appear in the Results Table, which represent the x y coordinates of the centre of the mass of the target spot and its intensity. Save the Results Table (as "ResultsG.xls"). 
7. Activate "ImageR_ad.tif" and repeat 3-6, which will produce "RoiSetR.zip" and "ResultsR.xls"
8. Open the results tables ("ResultsG.xls" and "ResultsR.xls") in Excel and place the columns side by side, left and right as origin and target, respectively. For example, if you want to finally transfrom R-channel image to G channel, place "ResultsG.xls" in the left to "ResultsR.xls". 
9. Compare the values line by line, and pair the corresponding points. Eliminate the orphan points. Also eliminate the line showing "-1" values that represent the polishing window was too close to the border of the image. Finally we will have an excel file like "CP.xls".
10. Leave the columns of cx and cy and delete the other columns and header. Save the table as tab-limited text file ("CP.txt"). Now only four columns remain, from left to right, cx and cy of G channel, and cx and cy of R channel.
11. Run "python findLWM.py (input) (output)" and obtain the coefficients table. In the example, "python findLWM.py CP.txt TableLWM.txt".
12. In ImageJ, import the coefficient table "TableLWM.txt" as a Results Table. Activate the target image "ImageR.tif" and run "Interpolate_LWM" plugin, obtaining the _right_ image shown above.
## Remarks
* If the registration does not work, it is often the case that some of the fiducial markers are wrongly paired. First check the pairing carefully before increasing the number of markers.
## References
1. Churchman, L. S. and Spudich, J. a (2012). Colocalization of Fluorescent Probes: Accurate and Precise Registration with Nanometer Resolution. Cold Spring Harb. Protoc. 2012, pdb.top067918-top067918.
2. Churchman, L. S., Okten, Z., Rock, R. S., Dawson, J. F. and Spudich, J. a (2005). Single molecule high-resolution colocalization of Cy3 and Cy5 attached to macromolecules measures intramolecular distances through time. Proc. Natl. Acad. Sci. U. S. A. 102, 1419–1423.
3. Goshtasby, A. (1988). Image registration by local approximation methods. Image Vis. Comput. 6, 255–261.
4. Olivo-Marin, J. C. (2002). Extraction of spots in biological images using multiscale products. Pattern Recognit. 35, 1989–1996.
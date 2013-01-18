#fMRI Processing Check List
        
	* SPM
	** FSL
	*** See powerpoint examples) 
	<<recommendations>>
	
## Preprocessing 
	

### Slice Timing (Optional)
 
Slice timing performs a phase shift to correct event related fMRI for differences in acquisition time between slices in a TR. May spread artifacts depending on interpolation method. Longer the TR, more relevant it is. Typically recommended.

Skip For Sparse/Clustered Sparse: TA << TR;

For continuous: TA = (TR/#_slices)*(#_slices – 1);  

[SPM] fMRI_T = 16 or # of slices, Adjust fMRI_T0 to reflect reference slice (e.g., if ref slice = 1, fMRI_T0 = 1, if ref slice = mid, fMRI_T0 = fMRI_T/2)

[NIPY] Slice timing done concurrently with realignment - must specify order of slices.

### Realignment 

Make sure b-spline interpolation is used for reslicing (may skip reslicing when using SPM and including reslicing at the coregistration step)

Residual movement related variance:

 - Movement x susceptibility x distortion interaction;  
 - Movement x suscept x dropout interaction;
 - Spin history effects; 
 - inter-volume movement 
(may choose to include motion params in 1st level GLM – see below for SCM, may choose to perform field map correction (Manual_FieldMap_v2.0.pdf)

### Coregistration

Should be manually verified at all times. FSL BBR or BBRegister from FreeSurfer highly recommended.

   overlay surface/anatomy on mean image
 
### Normalization

Generate a single ANTS template across all subjects (even when you have multiple groups). Warp the ANTS template to an MNI space atlas. Make a composite transform so that a single interpolation step can be used. Check the deformation field for every participant. Normalization can be applied to beta/cope images.

### Smoothing 

	tradeoff  between SNR and localization, kernel 2,3 x voxel size

Smoothing (a.k.a. spatial low pass filtering) averages data points with their neighbors and should improve your signal to noise ratio. It blurs sharp edges because it suppresses the high frequency signal and enhances the low frequency signal.  In SPM, smoothing is based on the Gaussian curve and Full Width Half Maximum criterion: the width of the curve, at half its maximum height.  If you enter one value, SPM assumes you want isotropic [cubical] smoothing...thus, entering one value is the same as entering 3 equivalent values.  Alternatively, you can enter 3 different values to set a non-isotropic smoothing function, e.g., 7x7x12.  

<< Typically you enter values 2-3 times your voxel dimensions for group analyses, or minimal smoothing for individual subject space analyses>>

##	 QA and First Level Model Specification

1.   Check behavior

    << Look at distributions of accuracy or other behavioral measures (e.g., reaction time) >>

2.	 QA (art) – detect outliers in global signal and motion 
	 a.	Calculations done on Single Sessions (“runs”)
	 b.	Thresholds: Tag outliers in global signal and motion, Z=3 is a recommended threshold for  global signal intensity. (***Ref:  art Experiment) 
	Motion thresholds depend on subject population and whether PACE was used.
	
	<< Suggestion: use scan2scan motion calculation rather than scan2reference. Scan2Scan thresholds for typicals could range from [.5, 1] for children may need to 2mm scan2scan. >>
	
	Composite motion is euclidean norm (**in mm**) of control point trajectories. (art converts the 6  rotation/translation parameters into another 6 parameters characterizing the trajectories of 6 points located on the center of each of the faces of a bounding box around the brain, and then it computes the maximum scan-to-scan movement of any of these points as the single 'composite' scan-to-scan movement measure (which is thresholded to find outliers).

	 << Recommendation  Z=3 for global intensity threshold , motion 	derivative(scan2scan) threshold of [.5 1] or 2 for pediatric. Document # of outliers per subject, per condition***, per group and between groups. If there is a significant difference between groups, either match groups on motion/artifacts and/or perform ANCOVA. >>

3.	QA (art) SCM Stimulus correlated motion:  
	The SCM option quantifies the degree of stimulus correlated motion based on the task onsets and motion parameters.  This mxn matrix of correlation coefficients is generated where m is the number of time points and n is the number of conditions in the experimental design.  This information may be useful when deciding on whether or not to include motion parameters as nuisance regressors in the first level GLM.  Including parameters as covariates can increase sensitivity, especially in event related designs.   However, if the motion parameters are correlated with the task conditions, including the parameters as covariates could eliminate task activation because one regresses out the variance associated with the task.  It has been shown that a modest degree of SCM (e.g. r = .2) may result in a significant decrease in spatial extent and T statistics (***Johnstone et al., HBM, 2006). Between group differences in SCM may create artifactual between group differences in results (Ref:  Bullmore et al., HBM, 1999).  

	<< Recommendation  Check SCM per subject, per group, between groups. If you have a `mean correlation > .2`, may not want to include motion parameters in first level models. If there is a significant difference between groups, either match groups or perform ANCOVA. >>

4.       Check design matrix always.
 
5.	 Check Power Spectra of task conditions (art, SPM) to determine appropriate HPF.

	 << Choose HPF to the right of the fundamental frequency of your tasks**>>
	
6.	 Created analysis mask (e.g., Freesurfer, BET …) for first level model estimation. 32 Channel SNR profile is a U shaped curve, effects mask calculation in SPM.

        << View mask together with mean epi image and anatomy overlaid. >>

7.	 Create correct contrast weights (pos/neg weights should sum to 1/-1 respectively [SPM])

8.       Percent signal change.
        
        [SPM] Calculates % signal change of the global mean. Requires contrasts to be specified properly and account for number of sessions.

        [Jeannette Mumford's howto][http://mumford.fmripower.org/perchange_guide.pdf]

##	Second Level Model Specification, Thresholds, ROI independence, Calculate BETAS!!

a.	Use ANCOVAS for between group analyses when the groups statistically differed (e.g, behavior, 
        artifactual time points, SCM)

       [Mean centering](http://mumford.fmripower.org/mean_centering/)

b.	Correct for Multiple Comparisons (e.g., FDR or FWE, whole brain, cluster, TFCE)

c.     Parametric Modulation may either be done with 2nd level contrast weights (e.g., [-1  0  1] for 
       linear) or with first level parametric modulators (see note d)

d.	Independence: Avoid double dipping “voodoo”

	<< create independent ROI which can be from 

	a) a different experiment   

	b) ½ the experiment (if you have lots of data) 

	c) anatomically defined  

	d) cross validation >>

e.	Extract mean BETA/Con values for within and between group differences in order to understand what is driving the result. Especially, for _parametric modulation_ and _interactions_.

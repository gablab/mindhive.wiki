1. Different software converters will extract B-values and gradient vectors differently. Always not which software is used to convert the data. dcm2nii is recommended for converting non-mgh sequence diffusion data.

2. Run the data through DTIPrep to determine outliers. Note: currently there is a bug in Nifti to Nrrd conversion that changes the voxel sizes slightly. This is being addressed. In the meantime you can remove the outliers detected by DTIPrep manually from the data.

3. Perform eddy current correction. In the future we will acquire blip-up, blip-down data that would make this much easier (with topup + eddy). 

4. Visualize the corrected data

5. Run a quick streamline dti tractography and make sure tracts look reasonable.
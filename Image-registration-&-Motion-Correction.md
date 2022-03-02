# Registration & motion correction
Visanalysis uses [ANTsPy](https://github.com/ANTsX/ANTsPy) for image registration functions. These can be used for motion correction or other image registration problems.

## Example motion correction script
/examples/motion_correction.py is an example script you can use out of the box for standard motion correction of volumetric time series data, or modify it to meet your needs. It can be called from the command line, as in:

`python motion_correction.py /path/to/example_data/registration/test`

The first argument is the base path to your data, without any suffixes. In this example script, this base path would point to files:
- test_channel_1.nii
- test_channel_2.nii
- test.xml

and output a merged (2-channel), corrected image:
- test_reg.nii
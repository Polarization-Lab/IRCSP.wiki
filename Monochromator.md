# Spectral Response of Boson 

## [single_cam_mono_sweep.py](https://github.com/Polarization-Lab/IRCSP/blob/master/calibration/monochromator/single_cam_mono_sweep.py)
> _Summary_
>This script plots the average count response over a specified ROI as a function of the monochromator wavelength. 

First, the monochromator and IR source needs to be aligned together. Collimate the IR source by adjusting the gray knob underneath the black arm, using the boson as live feed, until the image is as clear as possible. This knob moves the IR emitter relative to the rear reflector assembly and the focal point of the parabolic mirror. One way to verify that is it aligned is by checking the image of the filament at different wavelengths. If the images seems to have shifted or change in anyway other than in intensity, there is some diffraction overlap. See the image below as an example of an aligned IR source.

<img width="764" alt="IR_source" src="https://user-images.githubusercontent.com/84813157/166295297-f7667bb3-9d49-44a3-bfce-24c5597c127b.png">


Open the entrance and exit slits are far as possible. You should be able to see the slit open and close. Align the IR source arm to the entrance slit of the monochromator and set up the single boson to the exit slit. Adjust everything until you can see the filament (the 'E' shape). Then stop down the slits as needed. Set wavelength range in script between 7 and 13 microns, there will not be a visible beam from the IR source outside of this range. The ROI should be selected as the area of the image where the monochromator slit and IR source is visible. Run the python script in spyder.

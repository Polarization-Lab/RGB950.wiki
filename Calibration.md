In order to begin a calibration, first follow the steps in the startup page. Make sure the AxoStep Engine and AxoStep Viewer programs are running.

# Calibration Procedure
The RGB950 polarimeter can be calibrated by the user for use at four wavelengths: 451nm, 524nm, 662nm, and 947nm. The procedure is as follows:
1. Remove the camera from the rail.
> It may be easier to unplug the camera, remove it from the rail, then plug it back in BEFORE turning on the polarimeter.
2. Position the camera so that it points into the PSG.
> The optical axis of the camera should be aligned with the center of the PSG aperture. Do not allow the lens tube to enter the PSG aperture or serious damage will occur.
> Adjust the camera so that any debris in the PSG is not in view.
3. Choose the wavelength to calibrate.
> Only one wavelength may be calibrated at a time.
4. Click Settings on the AxoStep Engine window to bring up the live camera feed. Adjust the gain, exposure, and f-number to prevent overexposure.
> The camera settings will be different from those typically used in measurements of samples, especially the exposure time.
> Run a single measurements and check the exposure map to adjust the exposure setting.
5. Click Single Calibrate, on the calibration tab, to run the measurement and generate a new calibration file.
> The file will automatically be placed in the appropriate directory.
6. A popup showing the RMS value for the calibration. If it is less than 2%, then the calibration is successful.
> If the RMS is greater than 2%, one of the images in the sequence is likely overexposed. Refer to the Single Measurement page on correcting overexposure.
7. Repeat steps 3-6 for the remaining wavelengths.
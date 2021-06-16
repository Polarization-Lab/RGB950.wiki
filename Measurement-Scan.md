# Taking a Measurement Scan
A Measurement Scan is a series of measurements performed for a single wavelength and at multiple scattering geometries. It results in multiple .cmmi, .rmmd, and .bmmi files. After the series of measurements is complete, the sample stage and camera arm will return to their home positions.<br/>

In order to begin taking a measurement, first follow the steps in the startup page. Make sure the AxoStep Engine and AxoStep Viewer programs are running.

## Sample Setup
For a flat sample, mount such that the sample's face is centered and above the axis of rotation of the sample stage. Reducing the f-number to will make it easier to find the focal point in object space, but ensure that the f-number is changed back when alignment is complete.

## Measurement Settings - AxoStep Viewer
In the AxoStep Viewer window choose the wavelength, number of images to average, rotation (stage) angle, and tilt (arm) angle. Once the settings are chosen, hit Set AxoStep.
* Wavelength
> The RGB950 lightbox can produce light with a wavelength of 451 nm, 524 nm, 662 nm or 947 nm. The polarimeter is currently calibrated to use the first four wavelengths (the visible spectrum). If a different wavelength value is entered, erroneous Mueller matrix values are measured.
* Number to Average
> This setting controls the number of images that will be acquired at every step of retarder rotation to calculate the Mueller Matrix. The larger number provides lower noise and higher measurement repeatability at the cost of a longer measurement. 1 image to average is the default setting to use. Note that the Number to Average is different from the Measurement Steps in the AxoStep Engine software.
* Scan Table
> This table is populated with the parameters over which the scan is performed, in the order the individual measurements are taken. Generally, scans should be performed over scattering geometry rather than wavelength. 

## Camera Settings - AxoStep Engine
Hit Settings on the AxoStep Engine window to bring up the live image feed. Set the gain and exposure time in the software and the f-number on the camera lens.

To find the appropriate camera settings, first set the Tilt and Rotation to the position where the scattered light is brightest. This is typically a specular configuration at a high angle of incidence.
1. Press Measure Once to perform a preliminary measurement. 
>This will close the live camera feed, so reopen it by clicking Settings on the AxoStep Engine window once the measurement is complete. 
2. Navigate to the Exposure Map tab. 
>This tab shows, per-pixel, the maximum camera count across all 40 intermediate images. Overexposed regions will show up as orange. 
3. Move the reticle to the brightest area within the region of interest (it is ok if areas outside the region of interest are over or underexposed) and click Set Orientation. 
>The PSG and PSA now have the orientations which correspond to the intermediate image with the highest camera count for the selected pixel. 
4. Adjust the exposure, gain, and f-number to get this PSG/PSA configuration to have the highest possible camera count without overexposing. 
>The f-number should always be greater than 4 when performing a measurement. It is preferable to keep the gain lower when possible so it does not increase noise.


### Run Measurement Sequence

Press the Scan Button to perform the measurement.

Once the measurement is complete a file dialog box will appear prompting the user to save the scan data as a *.astp file. Then, a file dialog box will appear prompting the user to choose: add the scan measured data to the Current Image pull-down menu, or replace the images in the Current Image pull-down menu with the scan measured data. The scan data will be loaded into the viewer, and each scan image will become available in the Current Image pull-down menu on the main front panel.

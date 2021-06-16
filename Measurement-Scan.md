# Taking a Measurement Scan
A Measurement Scan is a series of measurements performed for a single wavelength and at multiple scattering geometries. It results in multiple .cmmi, .rmmd, and .bmmi files. After the series of measurements is complete, the sample stage and camera arm will return to their home positions.<br/>

In order to begin taking a measurement, first follow the steps in the startup page. Make sure the AxoStep Engine and AxoStep Viewer programs are running.

## Sample Setup
Mount the sample so that its face is centered and above the axis of rotation of the sample stage. 

## Measurement Settings
### AxoStep Viewer Settings
In the AxoStep Viewer window choose the wavelength, number of images to average, rotation (stage) angle, and tilt (arm) angle. Once the settings are chosen, hit Set AxoStep.
* Wavelength
> Allows the user to select the wavelength at which the measurement is performed. The RGB950 lightbox can produce light with a wavelength of 451 nm, 524 nm, 662 nm or 947 nm; and the polarimeter is calibrated for taking measurements using this set of wavelengths. If a different wavelength value is entered, erroneous Mueller matrix values are measured.
* Number to Average
>Allows the user to select the number of images that will be acquired at every step of retarder rotation to calculate the Mueller Matrix. The larger number provides lower noise, higher measurement repeatability and longer measurement. 1 image to average is the default setting to use. Note that the Number to Average is different from the Measurement Steps in the AxoStep Engine software. 
* Rotation
>
* Tilt
>

### AxoStep Engine Settings
Hit Settings on the AxoStep Engine window to bring up the live image feed. Set the gain and exposure time.
* Gain
>
* Exposure
>

### Run Measurement Sequence

Press the Scan Button to perform the measurement.

Once the measurement is complete a file dialog box will appear prompting the user to save the scan data as a *.astp file. Then, a file dialog box will appear prompting the user to choose: add the scan measured data to the Current Image pull-down menu, or replace the images in the Current Image pull-down menu with the scan measured data. The scan data will be loaded into the viewer, and each scan image will become available in the Current Image pull-down menu on the main front panel.

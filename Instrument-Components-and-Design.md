# Instrument Components and Design

The instrument is comprised of

* Bank of LEDs
* Diffuser
* Linear polarizer (LP)
* Large achromatic linear retarder (LR) in a motorized rotation mount
* Motorized sample rotation stage
* Optical rail on a motorized goniometric swing arm
* LR in a motorized rotation mount
* LP
* 16-bit monochrome CMOS camera

(3) and (4) form the Polarization State Generator (PSG); (7) and (8) form the Polarization State Analyzer (PSA)

### Polarization State Generator
The LED bank consists of four different kinds of LEDs corresponding to the four operating wavelengths: 662 nm (red), 524 nm (green), 451 nm (blue), and 947 nm (IR). The red LEDs are the brightest and have the largest spectral width. The IR LEDs are not currently used due to poor calibration quality in this waveband. Following the LED bank are several sheets of paper which produce diffuse illumination and make the irradiance more uniform.  

To generate polarized illumination, the LP transmits only linear polarization. The LR then converts this to some elliptical state. The particular state depends on the angle between the transmission axis of the LP and the fast axis of the LR. 

### Polarization State Analyzer
Turn on the monochromator located to the right of the tent. It is the large, teal-colored box. The power switch is the green button on the front of the box. Let the monochromator warm up and stabilize for 5 minutes.  Verify the Stepper is aligned properly (often meaning: check to see if the beam is collimated).   Mount the sample in either transmission or reflection. 

### Sample Stage and Camera Arm
To ensure proper calculations in the Mueller Matrix, the images taken by the Stepper cannot be saturated. Saturation occurs when the maximum number on the image intensity scale is above 65,536.  The maximum intensity will change as the Stepper retarders iterate through different polarization states. 

Ways to control intensity: 
    *Add ND filters in the cage plate before the Glan Thompson polarizer. (The usual method.)
    *Electronic shutter Speed (ES) changes exposure time.  Set the “Exposure time setting” to “Electronic Shutter”. Set the desired electronic shutter setting (0.03s – 10s). 

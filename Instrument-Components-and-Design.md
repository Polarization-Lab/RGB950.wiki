# Instrument Components and Design

The instrument is comprised of

* Bank of LEDs
* Diffuser
* Dichroic film linear polarizer (LP)
* Large-aperture achromatic linear retarder (LR) in a motorized rotation mount
* Motorized sample rotation stage
* Optical rail on a motorized goniometric swing arm
* True zero-order quartz LR in a motorized rotation mount
* Dichroic film LP
* Computar M0814-MP2 camera lens
* 16-bit monochrome Photometrics Prime 95B Scientific CMOS camera

(3) and (4) form the Polarization State Generator (PSG); (7) and (8) form the Polarization State Analyzer (PSA)
<p align="center">
  <img src="https://github.com/Polarization-Lab/RGB950/blob/main/wiki_images/rgb950.jpg" width="500">
</p>

### Polarization State Generator
The LED bank consists of four different kinds of LEDs corresponding to the four operating wavelengths:
* Red 662 nm, FWHM: 22.34 nm
* Green 524 nm, FWHM: 34.63 nm
* Blue 451 nm, FWHM: 19.65 nm
* IR 947 nm, FWHM: 39.7 nm

The IR LEDs are not currently used due to poor calibration quality in this waveband. Following the LED bank are several sheets of paper which produce diffuse illumination and make the irradiance more uniform.  

To generate polarized illumination, the LP transmits only linear polarization. The LR then converts this to some elliptical state. The particular state depends on the angle between the transmission axis of the LP and the fast axis of the LR. 

### Polarization State Analyzer
Light scattered off of the sample is collected by the camera lens and then passes through the second rotating LR in order to rotate the polarization state. The light then transmits through the second LP and onto the detector. The combination of the rotating LR and LP changes the polarization state which the PSA is most sensitive to.

In its current configuration, the camera has a full field of view of about 8.5 cm at the sample plane. The sensor is 13.2 mm by 13.2 mm (18.7 mm diagonal) and the camera has a dynamic range of 50,000:1.

### Sample Stage and Camera Arm
To measure off-specular scattering geometries, the sample stage and camera are able to rotate. The angle of incidence and angle of capture are referenced from the axis of the light source. In the control software, the stage rotation is referred to as "rotation" and the arm rotation is referred to as "tilt."

The sample stage is 68 cm from the light source aperture and 37 cm from the entrance pupil of the camera optics.

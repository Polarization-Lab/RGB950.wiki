The RGB950 polarimeter can be calibrated by the user for use at four wavelengths: 451nm, 524nm, 662nm, and 947nm (See Appendix B for more information about the RGB950 spectrum). The procedure is as follows:
1.	Turn on the RGB950 Control Unit and Computer (see Figure 1).
Note: An OSC user account is required to access the RGB950 system.

2.	Turn on the lightbox power supply (see Figure 3). 

3.	Install the diffuser film into the light source (Figure 2). 
Note: Normally, this film is already installed.

4.	Turn on the Velmex VXM-2 motor controller (Figure 7).

5.	Direct the camera into the PSG as shown in Figure 32.
Note: Place the front of the lens about 2-3 inches from the output port of the PSG. Do not allow lens to enter the PSG aperture or serious damage will occur.

6.	Run AxoStep Engine software and wait for the system to be ready by checking that the three indicators (Sensor Camera, Sensor Motors, and Fixture) in the AxoStep Engine window (Figure 8) are green.
Note: Make sure the Control Unit Power Switch (Figure 1) is on. 
Note: If the Sensor Camera indicator is red, exit AxoStep Engine, disconnect the internet cable of the RGB950 computer and repeat step 6.

7.	Run AxoStep Viewer software and select the appropriate wavelength (451nm, 524nm, 662nm or 947nm) in the Measurement Tab (Figure 20). Then, press the Set AxoStep button to set the wavelength in the lightbox.
Note: Shortcuts to run the AxoStep Engine software and the AxoStep Viewer software are available in the RGB950 computer desktop. 

8.	In the Live Image window (Figure 9), set the Gain = 1 and select an exposure time (Shutter value) that prevents saturation. For example, set the intensity camera to by about 75% of max (4080). The optimum configuration of the camera settings for the four wavelengths is shown in Table 3.

9.	Calibrate at the selected wavelength pressing the Single Calibrate button (Figure 26) in the Calibration Tab (Figure 25). If the RMS value is less than 3%, the calibration is successful; otherwise, reduce the exposure time value and repeat the calibration.

Note: Check the Show Advanced Calibration Functions box in the Calibration Tab (Figure 25) to be able to use the Single Calibrate button (Figure 26).

10.	Now the RGB950 is ready to perform measurements using the selected wavelength. To start a new calibration, simply follow the procedure described above from point number 7.
Note: Once this procedure is performed for the four wavelengths, the RGB950 calibration is complete.
Note: The Calibration and Alignment tab (Figure 12) shows a list of all of the wavelengths at which the system is currently calibrated. When a single-wavelength calibration is performed (see step 9), the system updates the existing entry at that wavelength, or it add a new entry at the new wavelength

The AxoStep software was originally designed for a related product, the AxoStep Imaging Mueller Matrix Polarimeter. In the RGB950 Polarimeter, the motorized PSA arm (see Figure 6) is controlled by the Axostep software using the Tilt angle controls (Figures 20 and 21).
 
Figure 21. Tilt scan controls used to control the motorized PSA arm.
Scan measurements with the PSA arm are performed by selecting Tilt Scan from the Scan Type pull-down menu on the Measurement Tab as shown in Figure 21.
To program a scan measurement, enter the scan parameters: Wavelength, Number to Average, Pause, and complete the Tilt Rotation Coords List by clicking the Enter BY Hand button.
 
Figure 22. Home position of the PSA arm. In the Axostep software, home position is set to 0o (Tilt angle = 0o).
When the system is turned on, the Axostep Engine set the PSA arm and the Sample holder to its home position. The home position of the PSA arm is at 30 degrees with respect to the center of the PSG as shown in figure 22. In the Axostep software, home position is set to 0o (Tilt angle = 0o). From the home position, the PSA arm can rotate from 20 to 217 degrees with respect to the center of the PSG (clockwise direction). In the Axostep software, this travel range is set to: -10 to 187 degrees. Table 2 shows a list of angular positions of the PSA arm and its configuration in the Axostep software.
PSA arm position

(Degrees)	Axostep software
“Tilt angle”
(Degrees)	Description
20	-10	Closest position between PSA and PSG heads.
30	0	PSA Home position.
217	187	PSA travel limit.
Table 2. Angular positions of the PSA arm with respect to the center of the PSG and its configuration in the Axostep software. 
The Sample holder can rotate 360 degrees around its axis. From its home position, the Sample holder rotates counterclockwise direction.
To start a rotation scan, press the Scan button (Figure 21). The following progress dialog box will appear.
 
Figure 23. Progress dialog box.
The Total Progress indicator shows which point in the scan is currently being acquired.
The progress bar for Data Acquisition displays the progress of the current Mueller Matrix Image measurement being performed.
The progress bar for Image Processing displays the progress of the image processing (data reduction) on the most recently acquired Mueller matrix image data set.
Once the measurement is complete a file dialog box will appear prompting the user to save the scan data as a *.astp file. Then, a file dialog box will appear prompting the user to choose: add the scan measured data to the Current Image pull-down menu, or replace the images in the Current Image pull-down menu with the scan measured data. The scan data will be loaded into the viewer, and each scan image will become available in the Current Image pull-down menu on the main front panel.
3.5.3 Rotation scan measurements with the sample holder. 
The AxoStep software was originally designed for a related product, the AxoStep Imaging Mueller Matrix Polarimeter. In the RGB950 Polarimeter, the motorized sample holder (see Figure 6) is controlled by the Axostep software using the Rotation angle controls (Figure 24).
 
Figure 24. Rotation scan controls used to control the motorized sample holder.
Rotation scan measurements with the sample holder are performed by selecting Rotation Scan from the Scan Type pull-down menu on the Measurement Tab (Figure 20).
When the system is turned on, the Axostep Engine set the PSA arm and the Sample holder to its home position. The Sample holder can rotate 360 degrees around its axis. From its home position, angles > 0 will rotate the sample holder counterclockwise.
To perform a rotation scan measurements using the motorized Sample holder stage, enter the scan parameters: Wavelength, Minimum Rotation Angle, Maximum Rotation Angle, Rotation Increment, Tilt Angle (PSA arm angle), and Number to Average. To set the PSA arm angle, see section 3.5.2 for more information on how to use the PSA arm stage.
Press the Scan Button to perform the measurement. A dialog box similar to the one shown in Figure 24 will appear.
Once the measurement is complete a file dialog box will appear prompting the user to save the scan data as a *.astp file. Then, a file dialog box will appear prompting the user to choose: add the scan measured data to the Current Image pull-down menu, or replace the images in the Current Image pull-down menu with the scan measured data. The scan data will be loaded into the viewer, and each scan image will become available in the Current Image pull-down menu on the main front panel.

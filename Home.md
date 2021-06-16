# Welcome to the RGB950 wiki!

![](https://github.com/kira-hart/stepper-polarimeter/blob/master/wiki_images/Full_Logo3gray.png)
<br/>
This document describes operation of the Axometrics RGB950 polarimeter located in Meinel 767. This document is broken into 5 sections

1. [Instrument Components and Design](https://github.com/Polarization-Lab/RGB950/wiki/Instrument-Components-and-Design)  <br/>
2. [Instrument Operation](https://github.com/Polarization-Lab/RGB950/wiki/Instrument-Operation) <br/>
3. File Structure and I/O<br/>
4. Calibration<br/>
5. Polarimetric Data Analysis<br/>

## Instrument Overview
<p align="center">
  <img src="https://github.com/Polarization-Lab/RGB950/blob/main/wiki_images/rgb950.jpg" width="500">
</p>
The RGB950 is a Mueller Matrix imaging polarimeter. To reconstruct the Mueller matrix of a sample the Stepper Polarimeter measures a sequence of 40 images at varying polarization state generator (PSG) and polarization state analyzer (PSA) configurations. These 40 measurements set up a system of linear equations that relate the measured flux to the Mueller matrix elements. This linear system is called the polarimetric measurement equation. 


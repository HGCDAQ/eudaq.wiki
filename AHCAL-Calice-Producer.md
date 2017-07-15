# Introduction
Wiki page for July test beam operation:
(http://flcwiki.desy.de/AHCALandHGCALTestBeamCERN2017)

Describe beam test setup of AHCAL:
 * 6 modules with 13x13 channels
 * Event size
 * Triggering and event rate


# Emulation of AHCAL data
Code in `producers/calice`. 
### How to compile?
Use `-D BUILD_ahcal=ON` option during `cmake`

### How to run it?
  * For running it standalone:  
```
./STARTRUN ahcal
```  
  * For running together with other producers:
```
./STARTRUN all
```
The difference is that in the later case the onlinemonor used from `producers/cmshgcal/onlimenmon`

### What it does?

Describe what kind of data is generaetd

Sample data of various sizes are being uploaded here: https://cernbox.cern.ch/index.php/s/itkM8CphNXtueif
One needs to put them into `data/ahcal` subfolder. Number of triggers in the data sets:
* Run 45129: 1197 triggers
* Run 45131: 4953 triggers
* Run 45138: 69313 triggers
* Run 45564: 601979 triggers


# Running for real data taking
?
what's the difference with respect the emulation

# More material
* [AHCAL codes for EUDAQ2](https://github.com/eudaq/eudaq/tree/master/user/calice)



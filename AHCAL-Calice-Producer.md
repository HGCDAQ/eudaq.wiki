# Introduction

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

### What is does?

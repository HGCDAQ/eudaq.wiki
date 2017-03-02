Welcome to the HGCAL DAQ wiki for 2017 Test Beams!

Here we should describe:
* Code of euDAQ
* Code for RPI
* [[Test page|Test-page]]

# Tasks
0
*Description:* Implementing "producer": We need to modify the producer to read in the status of the GPIO pins on target RPIs.
*What to do:* This will involve making an efficient connection with the PIs (i.e. more efficient than an ssh connection: possibly opening a UDP port and somehow accessing the status of the pins). This will also involve modifying the Event class so that each EventPlane holds information regarding the RPI index and the status of the GPIO pins.
*Assigned to:*
*Status:* Incomplete

0
*Description:* Implementing "data collector": This will involve modifying the DataCollector class so that is able to parse data coming in from the RPIs, appropriately concatenate it (or do whatever is required for EUDAQ to be able to store all the RAW data in some format). With lower priority at the moment, we also need to make a decoder, to translate this raw data into, for instance, an occupancy map, and to store this data in ROOT format.
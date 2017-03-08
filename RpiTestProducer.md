# What is this

The idea is to generate fake data on RPI modules, send it over the switch and receive by our DAQ.

# Test TCP server scripts

# Rpi producer 

# To do list: 
a) Instead of low level sockets one should be able to use TCPClient object (class in eudaq), which may simplify things.
 b) Need to switch to UDP instead of TCP (since IPBus we plun to use is UDP). This should be straightforward in the low-level implementation, but not clear about high level (there is no UDPClients in eudaq)
c) Make the format of the fake data more realistic. 
d) Test with realistic dataflow rate
e) Write the raw data on file
f) Think of how to combine data from multiple sources.
g) Start remote TCP server on configure (Tanmay has done similar thing in his codes, just need to propagate here.)
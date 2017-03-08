# What is this

Before we get functioning hexagon boards the idea is to generate fake data using RPI modules, send it over the switch and receive by our DAQ. The codes in *./sandbox* attempt to do that. The idea is to start simple TCP servers on RPI boards which can accept commands (start/stop) and send data via TCP socket. On the side of euDAQ, the [RpiTestProducer.cxx](https://github.com/HGCDAQ/eudaq/blob/tb2017/sandbox/src/RpiTestProducer.cxx) is responsible to connect to the server and get data from it. 

# Test TCP server scripts
This should work on any OS with python installed.  
 * In one terminal window run `./fakeDataGeneratorTCP.py`. It starts the TCP server which will wait for commands.
 * From another terminal do: `./testTCP_client.py ANYTEXT`. Observe what happens in both windows.
 * Now, from the client window run: `./testTCP_client.py START_RUN`. This will make the server to send data.
 * Play with it.

# Rpi producer 
It implements lo-level socket connections to the TCP server, sends start/stop commands and receives the data. Here is how to start it:
 * Keep the `./fakeDataGeneratorTCP.py` running in one of the terminals.
 * From another terminal, go to the root of eudaq and execute: `./STARTRUN rpi`. This will start the producer.
 * Load config file from *sandbox/conf/RpiTestConfig.conf*
 * Now, you can `Start` and `Stop` runs. Observe the messages in LogCollector and other windows.

## To do list: 
- Instead of low level sockets one should be able to use *TCPClient* object (class in eudaq), which may simplify things.
- Need to switch to UDP instead of TCP (since IPBus we plan to use is based on UDP). This should be straightforward in the low-level implementation, but not clear about high level (there is no *UDPClient* in eudaq)
- Make the format of the fake data more realistic. 
- Write the raw data to a file
- Test with realistic dataflow rate
- Think of how to combine data from multiple sources.
- Start remote TCP server on configure (Tanmay has done similar thing in his codes, just need to propagate here.)
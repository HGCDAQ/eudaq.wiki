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
- [x] Write raw data to a file.
- [x] Test with realistic dataflow rate.
- [x] Make the format of the fake data more realistic. Use 32 bit words as going to come via IPbus.

## Useful commands
* Check if a port is open on remote host: `nc -w $TIMEOUT_SECONDS -v $HOST $PORT </dev/null; echo $?`  
For example: `nc -w 2 -v pcncu21.cern.ch 80 </dev/null; echo $?` 

### Old plans: 
- ~~Instead of low level sockets one should be able to use *TCPClient* object (class in eudaq), which may simplify things.~~
  * This is no longer the plan. We are going to use IPbus in the real data-taking.
- ~~Need to switch to UDP instead of TCP (since IPBus we plan to use is based on UDP). This should be straightforward in the low-level implementation, but not clear about high level (there is no *UDPClient* in eudaq).~~
  * This is no longer the plan. We are going to use IPbus in the real data-taking.
- ~~Start remote TCP server on configure (Tanmay has done similar thing in his codes, just need to propagate here.)~~
  * This is no longer the plan. We are going to use IPbus in the real data-taking.
- ~~Think of how to combine data from multiple sources.~~
  * This is being done by Arnaud in IPBusTest producer (using boost threads)
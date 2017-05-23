# What is this
This page describes the producer code that was used for data-taking in May 8-15 beam tests
It is based on the *RpiTestProducer* and it's recommended to study that code first: see [[RpiTestProducer wiki page|RpiTestProducer]]. Perhaps the only difference from that code is an implementation of the possibility to send a command with a run number ("START_RUN <NUM>") via TCP communication.  

The code is located under *producers/cmshgcal* and because the other producer there requires IPBus, it will compile only on machines with IPbus (aka Cactus) installed. That means only SLC6/CC7, but not Ubuntu :(  
See [[IPBus wiki|IPBus]] on how to install cacuts.

Instructions on how to run euDAQ during the data-taking is located
[[on this twiki|https://twiki.cern.ch/twiki/bin/view/CMS/CernTests2017#Instructions_to_run_with_EUDAQ_p]]

On this page we will only describe how to run it with emulation of the data-taking. For that we will need real data files taken by RPI. These files can be found on **svhgcal01** computer at */disk2_2TB/data/*

## Tcp server script
During real data-taking the script in *scripts/RpiDaqTcp.py* was run (note: it may not be up-to-date on this github, the latest version is on the raspberry). 
For the emulation we will use another script, *scripts/LocalDataOverTCP.py*, which is very similar, but has less options and only transfers an existing file to euDAQ.


 
## Rpi producer  The files for this test could be found on **svhgcal01** computer at */disk2_2TB/data/*
It implements low-level socket connections to the TCP server, sends start/stop commands and receives the data. Here is how to start it:
 * Keep the *fakeDataGeneratorNew* running in one of the terminals.
 * From another terminal, go to the root of eudaq and execute: `./STARTRUN testrpi`. This will start the producer.
 * Load config file from *sandbox/conf/RpiTestConfig.conf*
 * Now, you can `Start` and `Stop` runs. Observe the messages in LogCollector and other windows.
 * *fakeDataGeneratorNew* picks up a file from local directory and submits it over to euDAQ.
 * Online Monitor is useless for this particular test. See [[RpiProducer wiki page|RpiProducer]] for a more useful test.


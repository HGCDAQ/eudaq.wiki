# What is this
This page describes the producer code that was used for data-taking in May 8-15 beam tests
It is based on the *RpiTestProducer* and it's recommended to stude that code first: [[see RpiTestProducer wiki page|RpiTestProducer]].

[fdf|https://twiki.cern.ch/twiki/bin/view/CMS/CernTests2017#Instructions_to_run_with_EUDAQ_p]

# Test TCP server scripts


# Rpi producer 
It implements low-level socket connections to the TCP server, sends start/stop commands and receives the data. Here is how to start it:
 * Keep the *fakeDataGeneratorNew* running in one of the terminals.
 * From another terminal, go to the root of eudaq and execute: `./STARTRUN testrpi`. This will start the producer.
 * Load config file from *sandbox/conf/RpiTestConfig.conf*
 * Now, you can `Start` and `Stop` runs. Observe the messages in LogCollector and other windows.
 * *fakeDataGeneratorNew* picks up a file from local directory and submits it over to euDAQ. The files for this test could be found on **svhgcal01** computer at */disk2_2TB/data/*
 * Online Monitor is useless for this particular test. See [[RpiProducer wiki page|RpiProducer]] for a more useful test.


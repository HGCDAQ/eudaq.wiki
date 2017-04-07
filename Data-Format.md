Here we should document the dataformat of ORM/SkiRocs data.  
The format of the 4 SkiRoc data would probably be fixed to the one given by Alessandro, so we should only worry about the header added at the ORM level. At the moment we don't have that, but we can define one by ourselves (to be used in fake data generation).  
Below is a proposed version of such format.


## Version 1
 * Header

| Var    | type  | bytes  | Description | 
| :---   | :---: | ---: | :--- |   
| Version | unsigned char | 1    | A small number to indicate the version of the dataformat being used. <br/> This is to account for the possible change between different beam tests. | 
| Char (=0) | unsigned char | 1    | Just another char reserved for some other ID (just so have total number of bytes dividable by 4) | 
| Board ID | unsigned short | 2 | ReadOut board ID or ORM ID or HexaBoard ID (depending on how data packets are split) |
| Event number | unsigned int | 4 | Event number since the begin of RUN |
| Trigger ID | unsigned int | 4 | Triggers since the begin of RUN. <br/> Not clear if that would be possible. However it would be nice if ORM could count all incoming triggers and for each event tell the trigger count. This would help to synchronize the data between HexaBoards and wire-chambers. |
| Timestamp | unsigned long long | 8 | If possible we would like to have a timestamp with **nanosecond** precision (maybe even picoseconds?). This could be an absolute value or the time since the begin of RUN. |
| Total | |  20 | This is **5** words of 32-bits (used by IPbus transmission)|   

 * Data

| Var    | type  | bytes  | Description | 
| :---   | :---: | ---: | :--- |   
| data[]| array of unsigned chars |  30787  | Raw data from 4 skiroc chips|   
| 0xFF | one byte |  1  | Let's add 1 byte at the end to make the total be even|
| Total | |  30788 | This is **7697** words of 32-bits |   

Total of 32-bit words: 7697 + 5 = 7702 




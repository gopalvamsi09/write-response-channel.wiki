# Write Response Channel  

A slave uses the write response channel to respond to the write transactions. All write transactions have the completion signaling on write response channel. The write response is signaled for entire transaction but not for the individual transfers.

![image](https://user-images.githubusercontent.com/113415528/207226719-307e4047-7003-4a60-afcf-89ed96022fef.png)

                          Fig : Write Response Channel

## Write Response Channel signals

|Signal | source | Description |
|:-----|:-------|:-------|
|BID|Slave|This signal is the write response tag|
|BVALID|Slave|Write Response Valid. This signal indicates that the channel is giving a valid write response |
|BRESP|Slave|Write Response. This signal indicates the status of the write transaction|
|BREADY|Master|Response ready. This signal indicates that the master is ready to accept write response|
|BUSER|Slave| Optional user defined signal in write response channel. Supported only for AXI4|

## Read and Write Response Structure :

The AXI protocol is responsible for provide response signal for both read and write transactions.  
  * For read response, the signal is sampled on the read data channel.
  * For write response, the signal is sampled on the write response channel.  

The responses are :  
  * BRESP[1:0], for write transfers.
  * RRESP[1:0], for read transfers.  

### BRESP & RRESP encoding :

|BRESP[1:0] or RESP[1:0]|Response|
|:--------------|:-----------|
|0b00|OKAY|
|0b01|EXOKAY|
|0b10|SLVERR|
|0b11|DECERR|  

 

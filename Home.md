# Write Response Channel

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


# Single data transfer 

**Handshake**

Master sends ARADDR(address on which Read to be performed) with ARVALID to be high mentioning it's a valid address.
Slave asserts ARREADY informing it is ready to accept the operation. Now that the handshake is done it is ready for data transfer.  

**Data transfer**

In the next clock cycle after ARREADY is high or after some clock cycles Master asserts RREADY indicating it is ready.
Slave transfers data in RDATA bus with RVALID high.
Slave also asserts RLAST to be high as it is single data transfer.
Slave responds with RRESP to be high indicating the success or failure of each read transfer.  


**Multiple data transfers with a burst:**  

While the handshaking in progress, starting address of the burst ARADDR, burst type ARBURST, burst length ARLEN, burst size ARSIZE are sent to the slave.
In the next step, slave sends RDATA in the number of cycles as the number of data transfers mentioned before with each RVALID high.
Also, slave asserts RLAST for the last data transfer.  

**Read Transaction Ordering Rules :**  

* Read data with different IDs have no restrictions on ordering. So slave can send in any order.  
* The read data that having different IDs can be interleaved in any order.  
* The read data with same IDs should be transferred in the requested order.     


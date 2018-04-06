Welcome to the Modification-of-DCTCP wiki!
##### Brief Overview
T-DCTCP is modification of DC-TCP. The paper gives 3 modifications that we plan to implement in ns-3 as part of this project. They are as follows:

[1] Increasing cwnd when ECE = 0 in Congestion Avoidance algorithm

[2] Resetting alpha (Congestion Indicator) to zero once Delayed Ack Timeout Event occurs

[3] Dynamic calculation of Delayed Ack Timeout
#### Weekly Progress

##### Week 1: Understood Explicit Congestion Notification, that forms the basis of DC-TCP
1. Read the ECN rfc 3168 and cleared the doubts 

##### Week 2: Read the RFC 8257 - Data Center TCP (DCTCP): TCP Congestion Control for Data Centers
1.  Understood the requirements of Data Center 

2.  Analyzed how the requirements of Data Center are met by the proposed rfc

3.  Summary of the same can be found [here](https://github.com/Akshay6697/Modification-of-DCTCP/wiki/Summary-of-RFC-8257---Data-Center-TCP)

##### Week 3: Understood the implementation of DCTCP in ns-3
1.  Downloaded the DCTCP patch and noticed the implementation

2.  Applied the patch to ns-3 repository and uploaded to github

##### Week 4: Read the paper - TCP improvements for data center networks
1.  Understood the performance limitations of DCTCP and the proposed modifications

2.  Summary of the same can be found [here](https://github.com/Akshay6697/Modification-of-DCTCP/wiki/Summary-of-TDCTCP)

##### Week 5: Implemented modification 1: Increasing cwnd on ECE = 0
1.  Added the attribute 'ProtocolType' - decides which protocol to use 

2.  Added modification 1 - Wrote a new definition for CongestionAvoidance() in tcp-congestion-ops.cc file 

##### Week 6: 
1.  Located an error in our modification 1 code

2.  After discussing with Viyom sir, we implemented it by overriding IncreaseWindow() function from tcp-congestion-ops.cc 
file. We wrote an alternate code for the same in tcp-dctcp.cc (/src/internet/model/tcp-congestion-ops.cc)

3.  
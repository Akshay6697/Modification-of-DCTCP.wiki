Welcome to the Modification-of-DCTCP wiki!
##### Brief Overview
T-DCTCP is modification of DC-TCP. The paper gives 3 modifications that we plan to implement in ns-3 as part of this project. They are as follows:

[1] Increasing cwnd when ECE = 0 in Congestion Avoidance algorithm

[2] Resetting alpha (Congestion Indicator) to zero once Delayed Ack Timeout Event occurs

[3] Dynamic calculation of Delayed Ack Timeout
#### Weekly Progress

##### Week 1: Understood Explicit Congestion Notification, that forms the basis of DC-TCP

##### Week 2: Understanding the RFC 8257 - Data Center TCP (DCTCP): TCP Congestion Control for Data Centers

##### Week 3: Understood the implementation of DCTCP in ns-3

##### Week 4: Read the paper - TCP improvements for data center networks

##### Week 5: Implemented modification 1 - Increasing cwnd on ECE = 0
1.  Added the attribute 'ProtocolType' - decides which protocol to use 
2.  Implemented the new congestion avoidance method
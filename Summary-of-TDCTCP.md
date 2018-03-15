The objective of TDCTCP is to design an improved version of DCTCP that will provide low end-to-end delay while improving throughput and fairness.

Three modifications proposed in TDCTCP are described as follows -

#### [1] Modification of Congestion Avoidance
- In DCTCP, the sender calculates the fraction of marked packets in one congestion window (denoted as α). This serves as an indication of current level of network congestion. In the modification congestion window is increased according to the value of α in congestion avoidance state. 

![Modification-1](http://ieeexplore.ieee.org/ielx7/6451320/6465521/6465539/html/img/6465539-alg-1-small.gif)

- As a result of this modification, the algorithm uses the available buffer space more efficiently than DCTCP. As a result, the achieved throughput is also higher with TDCTCP.

#### [2] Resetting α after Delayed ACK timeout 
- The TCP protocol uses delayed ACK timeout to decrease the number of ACKs it has to send to the sender. 
- However, when a TCP flow experiences a delayed ACK timeout, it does not send any packet to the receiver for a long time because this timeout is generally higher compared to the flow's RTT. In this situation, the value of α is not updated and it does not reflect the present level of network congestion. DCTCP's congestion window is affected by this old value. This results in a high variation in DCTCP's congestion window.
- In the second modification, the value of **α is reset to 0 after every delayed ACK timeout**. It ensures better throughput while increasing throughput stability.
- There are two benefits resulting from this modification:
  1. The old value of α gives incorrect estimation of network congestion and after delayed ACK timeout, we need to calculate it from scratch.
  2. Since the old value of α remains very high, it hinders the increment of congestion window and this results in successive delayed ACK timeouts.

#### [3] Dynamic Delayed ACK timeout calculation 
- TCP's delayed ACK timeout is very high compared to RTT. This high value of delayed ACK timeout hampers the throughput and fairness of DCTCP flows. A low delayed ACK timeout value can be set in a static manner; however, this value may not be suitable for all DCTCP flows. To calculate the delayed ACK timeout dynamically, the third modification is proposed.
- This modification is based on the following assumptions:
  1. Packet arrival follows an exponential distribution (for modeling convenience and is only an approximation to the arrival process).
  2. Packet loss probability in the network is small (holds for DCTCP since it indirectly controls the occupied buffer size in the routers so that packet drop does not happen often).

![Modification-3](http://ieeexplore.ieee.org/ielx7/6451320/6465521/6465539/html/img/6465539-alg-2-small.gif)



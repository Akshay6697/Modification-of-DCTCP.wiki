#### Why vanilla TCP is not suitable for Data Centers ?
The performance of TCP is not satisfactory in DCNs due to some issues. Those issues are listed below -
- _TCP Incast_ - When a lot of flows are destined to a single machine, severe congestion occurs in the last node before the destination. The preconditions for TCP incast collapse are as follows:
  - High-bandwidth, low-latency networks with small switch buffers.
  - Clients that issue barrier-synchronized requests in parallel: the client does not issue new requests until all responses from the current request have been returned.
  - Servers that return a relatively small amount of data per request.
- _TCP outcast_ - Main reasons are:
  - Port blackout - A series of packets enter into the same switch from different input ports and compete for the only output port hence some of the packets get dropped when the queue in the output port becomes full.
  - Variations in RTT of different TCP flows - the flows with large RTT are less affected than the flows with small RTT.
- _Delayed ACK_ - The delayed ACK mechanism causes frequent timeouts due to RTTs which is in the order of 10 or 100s of microseconds. This leads to reduction in the throughput which affects performance of TCP in DCN in terms of spurious retransmissions and timeouts. (Solved by TDCTCP algorithm)
- _Latency Issue_ - Mainly due long queuing delay in switches. Short lived TCP flows (latency sensitive) are affected more than Long lived TCP flows (latency insensitive).
- _Psuedo Congestion Effect_ - Servers are usually virtualised, i.e., on same hardware multiple virtual machines are run. Clearly, Scheduling algorithms are used to allot hardware to VM, one at a time. Sender sends a packet which is received by the VM but it doesn't get hardware to process it. It is perceived by the sender that there is congestion in network when there isn't any.
This problem is solved by the usage of ParaVirtualised TCP.

#### DCTCP Algorithm -
- The switches (or other intermediate devices in the network) detect congestion and set the CE codepoint in the IP header.
- The receiver echoes the congestion info back to the sender, using the ECE flag in the TCP header.
- The sender computes a congestion estimate and reacts by reducing the TCP congestion window (cwnd) accordingly.

##### _Working_
- Sender must be able to determine the number of bytes sent that encountered congestion.  Thus, the normal ECN is not 
 sufficient.
- Brute force solution is to send an ACK for every packet. But this prevents use of delayed ACK .
- DC TCP introduced a boolean TCP state variable called DCTCP congestion encountered aka DCTCP.CE, used on receiver side.
- On sender side, few more variables are introduced as follows:
   - DCTCP.WindowEnd - 
   - DCTCP.BytesAcked - no. of bytes that were acknowledged during that window
   - DCTCP.BytesMarked - no. of bytes that encountered congestion during that window
   - DCTCP.Alpha - Congestion Estimate

_Algorithm for calculating DCTCP.Alpha and cwnd_
  
```

      1. DCTCP.BytesMarked = DCTCP.BytesAcked = 0

      2. while ( ACK no <= DCTCP.WindowEnd )
                {
			a.  BytesAcked = SEG.ACK - SND.UNA

			b.  DCTCP.BytesAcked += BytesAcked

                        c.   if( ECE flag is set)
                                DCTCP.BytesMarked += BytesAcked
		}

     3. M = DCTCP.BytesMarked / DCTCP.BytesAcked        //  Congestion level for current observation window

     4. DCTCP.Alpha = DCTCP.Alpha * (1 - g) + g * M     // g is between 0 and 1, called as estimation gain

     5. cwnd = cwnd * (1 - DCTCP.Alpha / 2)
 
     6. DCTCP.WindowEnd = SND.NXT                      // Set the next observation window

```


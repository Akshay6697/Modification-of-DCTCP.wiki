#### Why vanilla TCP is not suitable for Data Centers ?
The performance of TCP is not satisfactory in DCNs due to some issues. Those issues are listed below -
- _TCP Incast_ - The preconditions for TCP incast collapse are as follows:
  - High-bandwidth, low-latency networks with small switch buffers.
  - Clients that issue barrier-synchronized requests in parallel: the client does not issue new requests until all responses from the current request have been returned.
  - Servers that return a relatively small amount of data per request.
- _TCP outcast_ - Main reasons are:
  - Port blackout - series of packets enter into the same switch from different input ports and compete for the only output port hence some of the packets get dropped when the queue in the output port becomes full.
  - Variations in RTT of different TCP flows - the flows with large RTT are less affected than the flows with small RTT.
- _Delayed ACK_ - The delayed ACK mechanism causes frequent timeouts due to RTTs which is in the order of 10 or 100s of microseconds. This leads to reduction in the throughput which affects performance of TCP in DCN in terms of spurious retransmissions and timeouts. (Solved by TDCTCP algorithm)
- _Latency Issue_ - Mainly due long queuing delay in switches. Short lived TCP flows (latency sensitive) are affected more than Long lived TCP flows (latency insensitive).

#### DCTCP Algorithm -
- The switches (or other intermediate devices in the network) detect congestion and set the CE codepoint in the IP header.
- The receiver echoes the congestion info back to the sender, using the ECE flag in the TCP header.
- The sender computes a congestion estimate and reacts by reducing the TCP congestion window (cwnd) accordingly.

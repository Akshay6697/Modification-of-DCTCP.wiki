Welcome to the Modification-of-DCTCP wiki!

## Weekly Progress

### Week 1: 
*  Read the ECN rfc 3168 
*  Understood the implementation ECN in ns-3 
*  Set up the github repo, initialized the wiki

### Week 2: 
* Read the RFC 8257 - Data Center TCP (DCTCP)
* Understood the requirements of Data Center 
* Analyzed how the requirements of Data Center are met by the proposed rfc

### Week 3:
*  Understood the implementation of DCTCP in ns-3
*  Downloaded the DCTCP patch, applied the patch to ns-3 repository and uploaded to github

### Week 4:
*   Read the T-DCTCP paper
*   Understood the performance limitations of DCTCP and the proposed modifications

### Week 5:
*   Added the attribute 'ProtocolType' - allows choosing T-DCTCP protocol
*   Added modification 1 - Wrote a new definition for CongestionAvoidance() in tcp-congestion-ops.cc file 

### Week 6:
*  Found an error in our modification 1 code
*  After discussing with Viyom sir, we implemented it by overriding IncreaseWindow() function from tcp-congestion-ops.cc 
file. We wrote an alternate code for the same in tcp-dctcp.cc (/src/internet/model/tcp-dctcp.cc)

### Week 7:
* Discussed approaches for modification 2 with Mohit sir
* Chose the most feasible approach and implemented it

### Week 8:
* Read about writing test cases
* Writing test cases for protocol setting, Modification 1 and Modification 2

### Week 9:
* Testing for modification-1 and Modification-2 is done
* Thinking about approaches for modification-3

### List of files modified
* `/src/internet/model/tcp-socket-base.cc`
* `/src/internet/model/tcp-congestion-ops.cc`
* `/src/internet/model/tcp-congestion-ops.h`
* `/src/internet/model/tcp-dctcp.cc`
* `/src/internet/model/tcp-dctcp.h`


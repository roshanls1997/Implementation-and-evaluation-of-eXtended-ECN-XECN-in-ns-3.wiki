## Week 1
* Assignment allotted.
* Read about ECN.
* Read about how ECN marking is done in IP header and TCP header.
* met with sir.
* Learned about how XECN can be used to to estimate the number of packets marked by the router by using "11" codepoint which can be sent from reciever to sender in the ACK to inform the sender that the Data Packet of currently received packet was marked by router.

## Week 2
* We implemented the XECN by modifying the ECN properties in tcp-socket-base.cc.
* We added to new states in tcp-socket-state.h and tcp-socket-state.cc for XECN.
     + ECN_SENDING_CC - Receiver sends an ACK packet with both CWR and ECE bit set (SYN bit is 0).
     + ECN_CC_RCVD - Sender receives both CWR and ECE both set in received ACK.
* Now in tcp-socket-base.cc
    + We added a variable (count_cc), which counts the number of packets marked by the router. 
    + When receiver receives both CE and ECT bit set in IP header, instead of sending ECE we will sent CWR and ECE.       The XECN state will change to ECN_SENDING_CC.
    + When sender receives both CWR and ECE bit set in the ACK, the sender infer that the packet is marked by the router so count_cc is incremented by one. The XECN state will change to ECN_CWR_SENT.
* For testing we used RED AQM and Network topology shown below.
 
         10Mb/s, 2ms                            10Mb/s, 4ms
      n0--------------|                    |---------------n4
                      |   1.5Mbps/s, 20ms  |
                      n2------------------n3
         10Mb/s, 3ms  |                    |    10Mb/s, 5ms
      n1--------------|                    |---------------n5
we also disabled the hardrop because RED AQM drops the packet when avg queue length becomes more than maxth, which affects our counting of packets marked by the router.
so after running the XECN with RED AQM and above mentioned Network topology.

The output is

![output of runinng red-tests.cc with XECN](https://github.com/roshanls1997/Implementation-and-evaluation-of-eXtended-ECN-XECN-in-ns-3/blob/master/Screensot.png)

we see that packets marked count by router n2 is same at both router as well as sender side i.e 545.

## Week 3
* We merged XECN with ECN.
* The following changes were made:
    + In [tcp-socket-base.h](https://github.com/roshanls1997/Implementation-and-evaluation-of-eXtended-ECN-XECN-in-ns-3/blob/master/internet/model/tcp-socket-base.h) <br/>
      Added ExtendedEcn in enum <br/>
   ```
    typedef enum
    {
      NoEcn = 0,   //!< ECN is not enabled.
      ClassicEcn,  //!< ECN functionality as described in RFC 3168.
      ExtendedEcn
    } EcnMode_t;
    ```
    + In tcp-socket-base.cc, we are checking the mode of ecn.<br/>
      If the sender/receiver have **ecn mode as ClassicEcn** the the packet marked by the router will **not** be calculated at sender side. But when **ecn mode is ExtendedEcn** then the packet marked by the router will be calculated at sender side.
 
    


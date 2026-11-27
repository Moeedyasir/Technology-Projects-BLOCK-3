# Observing Network Traffic on Rapsberry Pi

## Task 1 --- Install tcpdump

Run:

    sudo apt install tcpdump

### Screenshot

![utc.passwd](images/screenshot2.png)
------------------------------------------------------------------------

## Task 2 --- Capture Network Traffic

Run:

    sudo tcpdump

Let the capture run for about 20 seconds.

### Screenshot

![utc.passwd](images/screenshot3.png)

### Questions

1.  What types of traffic do you observe?
Traffic is between Different ip addresses
2.  Can you identify IP addresses?
10.248.163.17.55848
3.  Do you see DNS queries?
17:27:35.191232 IP OA-LI-1ST-06.rus.roehampton.ac.uk.54431 > 10.248.172.147.7680: Flags [S], seq 4156585366, win 65535, options [mss 1460,nop,wscale 8,nop,nop,sackOK], length 0

### Reflection

Explain what network monitoring can reveal about system activity.
Monitoring different ip address and traffic flow.
------------------------------------------------------------------------

## Task 3 --- Security Discussion

### Questions

1.  Could sensitive information appear in network traffic?
Yes it could appear
2.  Why is HTTPS important for protecting communications?
its made specially for comminucations more secure then http. 
### Reflection

Describe what you learned about network visibility and security.
Confidentiality, Integritry, Availability.  


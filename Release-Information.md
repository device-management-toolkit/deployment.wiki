# March 2023 
Video: [https://files.slack.com/files-pri/T2D855GHX-F052QRXV8FR/open-amt-release-mar23-announcement-thumbnail.png](https://www.youtube.com/watch?v=TO1c9JaIYOM)
## Focuses
* Wired 802.1x for AMT devices
* Enterprise Assistant

## Background
Enterprise Assistant is a C# application that can be built and run as a standalone desktop app or a background service. Functions as a relay between RPS and other microservices. 

When a call gets made from RPC to configure 802.1x, it passes through RPS which talks to the Enterprise Assistant, which can then make the certificate request, TLS request, etc. 

## Demo 
Sample Web UI has new section "IEEE 802.1x". For each AMT profile, there can only be one 802.1x profile. As of right now, can only create one IEEE 802.1x profile. 

Demo is run on a docker compose stack with all the Open AMT Cloud Toolkit Components. The Enterprise Assistant is run on a Windows Server, which is configured with the domain services and certificate authority.

Command: .\rpc.exe activate -u "wss//[ip address]/activate" -n profile acm -v 

Functions the same as other device management functionality. 

## Next Steps 
* Enable wireless 802.1x configurations
* Giving more control to ISV's 


  
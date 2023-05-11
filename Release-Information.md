# March 2023 

## Recording
[![open-amt-release-mar23-announcement-thumbnail](https://user-images.githubusercontent.com/106174728/231868774-719fea04-0bd1-4d39-a3f6-8144d28713be.png)](https://www.youtube.com/watch?v=TO1c9JaIYOM)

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

# April 2023 

## Recording 
[![open-amt-release-roundup-apr23-thumbnail_720](https://github.com/open-amt-cloud-toolkit/open-amt-cloud-toolkit/assets/106174728/47525695-3be9-4d80-9ad3-e7caed5a3b9b)](https://www.youtube.com/watch?v=Fnef-nnvdsQ)

## Focuses 
* 802.1x Wireless 
* Enhancements for RPC-go 

## Background 
Currently we have implemented one off protocol EAP TLS, implemented wired 802.1x, now moved to implementing wireless 802.1x. Uses same UI as wired interface, API implementation so be a familiar 802.1x call, wiredInterface should be set to false pixie timeout isn't used and you can provide OFF protocol depending on which one is being used.

## Demo
## Next Steps


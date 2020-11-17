## [Raw Capture 1](https://github.com/colinChamp/Capstone/blob/master/captures/AlexaRequestsFiltered.pcapng)
## Analysis
From what I can tell the actual data transmission is 100% encrypted, as one would hope. The traffic appears to use TLS version 1.2 with the newest being 1.3. So somewhat outdated encryption but to my knowledge there is no major flaws with version 1.2. However there are a few unencrypted bits mixed in which were from my request "Alexa play WRUV", so I guess UVM needs to step up their encryption game. There are a few oddities I noticed in this process however.

1. There are two server the pi communicates with being 52.94.227.146 and 132.198.100.52
2. The TCP data is entirely in one direction

This second point being one that is perplexing as it appears that my voice requests are never sent to the Amazon servers but are still processed.

## [Raw Capture 2](https://github.com/colinChamp/Capstone/blob/master/captures/AlexaRequestFilteredDemo.pcapng)
## Analysis
I managed to capture the initial program launch this time which is started by 6 DNS queries 2 for api.amazon.com, 2 for spectrum.s3.amazonaws.com, and 2 for alexa.na.gateway.devices.a2z.com. Other than that though not much of not, just a few clear text API calls before the aforementioned TLS 1.2 encrypted data stream.
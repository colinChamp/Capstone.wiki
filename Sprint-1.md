# Objectives
Fully capture and attempt to decrypt Alexa traffic.

## Tasks
* TCPDUMP on Raspberry Pi
* Curl to test TLS 1.2 decryption
* Change the source code to intercept keys

Update: Code uses libcurl, meaning the original curl key dumping works
* Burp suite as a proxy?
* Dump memory?

## Resources
* https://floatingoctothorpe.uk/2017/decrypting-https-traffic-without-a-key.html
* https://iponwire.com/ssl-tls-handshake-detailed-for-version-1-2/
* https://wiki.wireshark.org/TLS#TLS_Decryption
* https://curl.se/mail/lib-2018-10/0047.html
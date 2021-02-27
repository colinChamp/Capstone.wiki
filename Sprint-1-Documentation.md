# Tasks
## TCPDUMP on Raspberry Pi
### Execution
* First SSH into the Pi and create two terminals whether through tmux or screen
* Next on one terminal run `tcpdump -i eth0 -w dump.pcap`
* Switch to the second terminal and start Alexa with `sudo bash /home/pi/startsample.sh`
* Issue commands to Alexa to capture
* When done `ctrl-C` the Alexa terminal and tcpdump terminal
### Analysis
* Copy the created *.pcap file to a machine with Wireshark, I used scp
* Open the file with Wireshark
* Upon opening you will notice there is a lot of data, that is because in this capture we also captured all the SSH traffic

![](https://github.com/colinChamp/Capstone/blob/master/pictures/TCPDump1.png)

* To filter that traffic enter `ip.addr==X.X.X.X && !ip.addr==Y.Y.Y.Y` where X is your Pi's IP address and Y is your workstations
* Hit enter, go to File>Export Specified Packets and create a new file with this filter applied

![](https://github.com/colinChamp/Capstone/blob/master/pictures/TCPDump2.png)


## Curl to test TLS 1.2 decryption
### Setup
* Next we are testing decrypting TLS v1.2 by dumping the ssl keys
* First we must find the IP or Hostname of the Alexa server using TLS 1.2
* Upon inspection of my file from above I found the IP to be `52.94.227.146`
* Next we craft a curl request to dump the SSL key
* Curl has a built in module called SSLKEYLOGFILE which will help us achieve this
* Our final command looks like `SSLKEYLOGFILE=ssl_log.txt curl --insecure --ciphers ECDHE-RSA-AES128-GCM-SHA256 https://52.94.227.146/index.html`
* Breaking that down we have the SSL key file declared first
* Next we call `--insecure` to allow for the keys to be dumped
* Next is `--ciphers` which is the TLS v1.2 keys the server is using, this can be found with the wireshark traffic we captured earlier

![](https://github.com/colinChamp/Capstone/blob/master/pictures/curl0.png)

* Finally is the url, specifying HTTPS
### Execution
* Much like last time we need to start two terminal sessions one for curl and one for tcpdump
* Start tcpdump with the same command as before `tcpdump -i eth0 -w curlDump.pcap`
* On the other terminal run the curl command we crafted
* Once that is done `ctrl-C` the tcp dump
### Analysis
* Copy the .pcap file and the ssl_log.txt file to a machine with wireshark
* Like before filter out SSH traffic, leaving you with something like this

![](https://github.com/colinChamp/Capstone/blob/master/pictures/curl1.png)

* Next in Edit>Preferences open the Protocols drop down and select TLS

![](https://github.com/colinChamp/Capstone/blob/master/pictures/curl2.png)

* As shown above select the created ssl_log.txt in the (Pre)-Master-Secret log field
* Hit okay and see that some of the traffic has been decrypted

![](https://github.com/colinChamp/Capstone/blob/master/pictures/curl3.png)

* In our case because the server does not have an index.html page we are returned a 404 as shown in packet 56

## Find where in the code it communicates


## Inject something into the code

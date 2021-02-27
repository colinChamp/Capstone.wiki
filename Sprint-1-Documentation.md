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
* This section is a bit less straight forward, as I trawled through the source code to try and understand how it communicates
* To start I looked at the `SampleApp/src/SampleApplication.cpp` file, as it is the main file which we are using to test Alexa
* This file itself is roughly 1,900 lines of code, however by simply searching for HTTP we come across this code snippet

![](https://github.com/colinChamp/Capstone/blob/master/pictures/code1.png)

* Following `AVSCommon/Utils/src/LibcurlUtils/LibcurlHTTP2ConnectionFactory.cpp` we find it calls `AVSCommon/Utils/src/LibcurlUtils/LibcurlHTTP2Connection.cpp` which has the code for verifying the SSL version which is useful for later
* That code leads us to `AVSCommon/Utils/src/LibcurlUtils/LibcurlHTTP2Request.cpp` which has the next piece of the puzzle in this code

![](https://github.com/colinChamp/Capstone/blob/master/pictures/code2.png)

* This snippet shows us that the communications happen via HTTP GET and HTTP POST
* Using this information we can search the whole code for the HTTP POST code, which is found in `AVSCommon/Utils/src/LibcurlUtils/HttpPost.cpp`
* In this code is where we will inject something

## Inject something into the code
* This section is just a small bit of C++
* To do this edit the respective files on your Pi
* First we need to add `#include <iostream>` at the top of the HttpPost.cpp file to allow for us to print to console

![](https://github.com/colinChamp/Capstone/blob/master/pictures/code3.png)

* Next in the first three `HttpPost::doPost` functions we add `std::cout << "Colin was here";` 

![](https://github.com/colinChamp/Capstone/blob/master/pictures/code4.png)

* Save the file and recompile the application with `sudo bash /home/pi/setup.sh /home/pi/config.json`
* Upon a finished compilation run the program piping the output to a file with `sudo bash /home/pi/startsample.sh > /home/pi/output.txt`
* If all went well the file should have a single snippet like this

![](https://github.com/colinChamp/Capstone/blob/master/pictures/code5.png)

# Reflection
## What got done
For this sprint I am happy to report that I got quite a bit of work done. Not only did I capture all of ALexa's traffic but I managed to proof of concept decrypting communications with the AVS server. One thing I still need to look into with that is translating the bash commands to Libcurl in C++. I also feel like I understand a lot more about how the program communicates, via HTTP GET and POST, and can leverage that. And of course successful command injection in the HttpPost.cpp file.
### TCPDUMP
After my wiretap proved to be faulty last semester I decided to skip the middleman and just capture the packets on the Pi itself. Doing this was fairly straight forward, just running tcpdump with -i set to my ethernet port and -w to the pcap file. And while I could have filtered the traffic at the capture rather than during analysis I am more comfortable capturing everything then trimming that then possibly missing vital information. Of course wireshark makes filtering ridiculously easy so nothing too crazy there.
### Curl and TLS
This is where I had to start learning a lot more about protocols and networking tools. One of the things I never realized until this project was how many different encryption schemes TLS supports. I knew after heartbleed TLS and OpenSSL had to be hardened a lot but I never realized the extent. Learning more advanced curl flags and functions was a lot of fun too. Curl does most of the leg work when it comes to dumping TLS session keys but there was still some complexity with finding the right encryption scheme to specify. And it works flawlessly at decrypting application data with wiresharks built in decrypter. 
### Code
This was the part I was both most excited for and most dreading. I've always had a soft spot for coding and have been wanting to learn C++ for a bit so it was kind of a perfect excuse. As it turns out super complex programs like Alexa also have super complex code and diving into this was very much a frying pan into fire moment for me. One of the ways I actually tried to mitigate this was forcing myself to recreate an old python script I made in 2017. The python code itself was fairly complex with a lot of fuctions, some recursive, and general knwoledge of standard libraries like random and time. So by forcing myself to remake it I got more familiar with namespaces, the std:: libraries, functions and basic concepts like ints, arrays, and logic. However I still struggled with applying all of it as this code spans hundreds of documents and uses *.h files which I didn't know about. But with the help of Devin I was able to focus my brain a bit more, as I was overwhelmed. And using my basic knowledge with his guidance I managed to successfully inject some basic std::cout statements as a proof of concept. I still have a lot to learn in terms of this code but I think I understand a bit better where to start.

## What I didn't do
My original goal was to try and decrypt the traffic either buy altering the code or dumping the TLS Master-Secret keys. As it turns out that was a bit too ambitious for a 4 week sprint and I was forced to scale back. However with what I have learned this sprint I do believe I can do that next sprint.

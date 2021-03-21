# Tasks
## Locate/dump SSL keys either to console or a file
* This part is surprisingly simple since the Alexa application uses libcurl for its connections
* Simply run `export SSLKEYLOGFILE=keyfile.txt`
* Now run the sample app with `bash /home/pi/startsample.sh`
* Upon connection the keys will be dumped to the file

### Security Implications
Alright so obviously the ease of this is a huge security hole. Because if you have access to run that export command on the same user the runs the application you can easily nab that file to decrypt traffic. So how is this fixed?

#### Option 1 - Custom compiling curl
* Starting at line 3122 of `lib/vtls/openssl.c` in the most recent version of curl is the function to enable this feature.
* Theoretically by commenting out or replacing line 3118 `SSL_CTX_set_keylog_callback(backend->ctx, ossl_keylog_callback);` then recompiling this feature will not work. However it may break things if the variable is set in the first place.

#### Option 2 - Restrict ENV changes
* The export command itself is setting an environmental variable on your users session. This change does not persist in between reboots if not saved to a file like ~/.bashrc or ~/.profile.
* One of the ways to prevent this "exploit" is disable the user running the Alexa application from using export and making their env files read only.

#### Option 3 - Alexa user has no remote access
* Another option is making it so that the actual user the runs the Alexa application has no remote access options.
* While this doesn't stop attackers who may have root access it stops those who would otherwise have user access.
* Services to disable would be SSH, TELNET, FTP, anything that could let a remote attacker from interacting with the file system location the user is on.
* This also does not protect against those who have local access to the user, via a serial connection or otherwise.

#### Option 4 - Robust logging/Incident response
* This option is less for the home user of Alexa and more for the industrial but it is still a valid strategy
* Create a log event in your SIEM for when the env changes
* Have this event run a scriptlet to either shutdown the system, disable network access, or really any other measure to prevent possible compromise.
 
## Observe normal Alexa traffic decrypted
### General observations
* Data streams are either 416 or 448 bytes in length.
* POST headers contain a few things
    - method: POST
    - path: /v20160207/events
    - scheme: https
    - authority: alexa.na.gateway.devices.a2z.com
    - accept: \*/\*
    - authorization: Bearer Atza |API REFRESH TOKEN
    - content-type: multipart/form-data; boundary=WhooHooZeerOoonie!
* My one request was what time is it
    - That voice request response was handled by data stream 1 rather than data stream 27 which was the current active one.
    - Stream 29 was created to handle my request of "What time is it", sending a request for the time in Vancouver
    - Stream 27 appears to handle the speech synthesis specifically, activating when listening and when sending data to be said
![](https://github.com/colinChamp/Capstone/blob/master/pictures/Stream27.png)
    - After that stream 33, 35, and 37 were created seemingly to confirm the speech synthesis worked

## Observe Alexa traffic being left alone
Heads up: I forgot to run `export SSLKEYLOGFILE=keyfile.txt` for this session so the data I'm working with is encrypted still.
### What does it do while idle?
Nothing really, the process on the local machine waits for the wakeup word. Network traffic is pretty much just keepalives, DNS refreshes, and TLS refreshes.
* TCP keep alive - about 5 minutes 
* DNS - also about 5 minutes inbetween, which seems excessive to me
* TLS - about 15 minutes

So besides making a decent amount of network noise Alexa appeared idle and did not send unnecessary data. However I can only speak for the open sourced ones as the Amazon made devices may behave differently.


# Reflection
## What got done
This sprint was felt short to me although I don't know if that is the case or if its just a feeling I have. Despite this I got all of my stated goals done which is awesome. From finding a way to decrypt Alexa traffic to actual seeing what it's all about.
### TLS Keys
By far the hardest part of this sprint with the easiest solution was finding out how to get the TLS keys from each Alexa session. As it turns out it was easy as creating an environment variable. But that's not where I started looking. I spent most of my time in LibcurlUtils.cpp the file that handles the creation of curl requests for the Alexa program. However, despite having no luck in the code I did learn more about it in general. For example, for each request 5 curl settings are set.

1. CURL_SSLVERSION_TLSv1_2
2. CURL_HTTP_VERSION_2_0
3. CURLUSESSL_ALL
4. CURLOPT_SSL_VERIFYPEER
5. CURLOPT_SSL_VERIFYHOST

What this told me was that curl is using TLS 1.2, as I knew from my previous wireshark captures. Curl uses HTTP 2.0 which was new information as it would normally be encrypted. It uses verify peer/host model of connection, meaning that using the built in certificates on the system to confirm whether a SSL cert is valid. I also learned that during startup of the app before any wake words are made there are 4 calls to curl. Yet despite all this information I found of that SSLKEYLOGFILE is enabled by default in curl so by simply setting an environment variable I can get the keys. As mentioned before the ease of this is a fairly large security hole so I covered what to do to fix it.

### Reading the traffic
This was a bit less interesting than decrypting the traffic but important nonetheless. There are a few things I learned from analyzing this traffic however.
1. Alexa does not send extra traffic before woken up
2. Alexa events are sent in json format
3. Voice processing/sysnthesizing data is handled seperately from information from the requests, e.g. Alexa telling me the time will have two network streams, one for the speech synthesis, and one for the actual time.
4. One of the data boundaries is WhooHooZeerOoonie! which I just thought was funny as other packets use abcde123

However besides Alexa refreshing DNS every five minutes I didn't really see anything too crazy from the traffic, just traffic only when needed.

## What I didn't do
While I technically got all of my objectives done for this sprint I would have liked more time to capture and analyze traffic, as it took me an embarrassingly long amount of time to be able to decrypt it. I think a more through breakdown of the traffic will be a part of my next sprint along with a hardening guide to prevent attackers from being able to decrypt it.


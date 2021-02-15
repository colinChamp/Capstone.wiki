# Week 2
* What I worked on

This week I just focused on getting my Pi up and running again and capturing a TCPDump

* What I got done

I spun up the Pi again. Installed TCPDump and captured requests. I turns out my tap wasn't working right because I managed to capture the encrypted TCP traffic going both ways. 

* Issues

For some reason the Pi no longer responds to the wake up word "Alexa". The workaround was typing t and enter into the console output to simulate a button press to listen for commands. While inconvenient it works.

* Thoughts

The easy part is over, now to dive head first into the code to see if I can't unencrypt the traffic. Honestly what I'm dreading the most is compiling the custom code provided I find a way. Or if intercepting the encryption key is the only way then so be it.


***
# Week 3
* What I worked on

This week I researched TLS v1.2 and its encryption. Additionally, researching how it would be possible to decrypt that traffic in wireshark somehow. I also started looking into the Alexa source code to see how it communicates with its home base.

* What I got done

I managed to decrypt TLS v1.2 traffic from a the same server Alexa talks to. However this traffic was only just a curl command as a sort of proof of concept. I also located the code block that connects to that server.

* Issues

My issues come with that code block because they call a function from a seperate file which I have yet to find because I barely know C++. I also believe even if I find the code I may not be able to decrypt because curl has a nice built in function that allows you to scrape the pre-master-key needed to decrypt the traffic. Unless I want to delve into the curl source to input that same ability into this it probabvly isn't a viable option. As suggested this next week I will try burp suite to try and crack it.

* Thoughts

I feel like I'm really good at setting lofty goals which I can never accomplish. I don't know why I thought I would be able to magic my way through some random code. I think setting reasonable goals is a real skill I need to work on. 

***

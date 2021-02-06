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

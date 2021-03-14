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
# Week 4
* What I worked on

This week was a deep delve into the source code of the program to find how it connects and encrypts its traffic. In addition to this delve I looked for potential spots to dump ssl keys or otherwise change the code to read some data.

* What I got done

With the help of Devin I managed to track down the HTTPPost and plan out what I will inject. For now it will be a simple print to file whenever the method is called. I plan on including the time stamp to track when it is called and how many times.

* Issues

I struggled to find the most basic HTTPPost cpp file because I was thinking too high level in my approach. After discovering it used libcurl I just went whole hog on that rather than taking a step back to review the basics. Just like always I have some issues with scope.

* Thoughts

I am excited to inject some code because I have been learning C++ so being able to flex my skill a bit is very exciting. Combining that with editing the install files to compile my custom code and not from the main github repo is gonna be a fun little challenge. Here's hoping it goes smoothly.

***
# Week 5
* What I worked on

This week was patching the AVS code with a simple print to see if it would work and getting my final presentation setup

* What I got done

I succeeded in adding some custom code, compiling, and running it all. This marked the last part of my sprint goals so I just worked on my documentation and presentation

* Issues

Not a major one as per say but I left my documentation till the last minute and while I got it done and am happy with the result I should have done it sooner.

* Thoughts

Nothing crazy this week, looking forward to more code research but at the same time kinda dreading it. I feel bogged down by my other classes so hopefully that can get fixed soon.
***
# Week 6
* What I worked on

This week was just general research into how programming languages network, with me both looking into C++ and Python.

* What I got done

Nothing too tangible, some experimental programs mostly and research. 

* Issues

My issue this week was time. As the semester wears on I find workload increasing while my motivation is starting to falter. 

* Thoughts

I guess just trying to allocate my time better and keep my motivation up. Got some strategies I'm working on and they seem to be helping so I'm gonna keep that up.
***
# Week 7
* What I worked on

Planning out Sprint 2 fully and starting search for where the TLS key is stored in code/memory.

* What I got done

Got my print 2 plan done to a point which I am satisfied. It may be a bit ambitious but I divided it into simpler tasks so it will be less daunting.

* Issues

Actual search for the key is slow but that's because I am still learning the code.

* Thoughts

I might just dump where I suspect the keys are as recompiling the program isn't too much of hassle since cmake only recompiles changed files. Then try what I think are the keys with session wireshark traffic and see if it works.
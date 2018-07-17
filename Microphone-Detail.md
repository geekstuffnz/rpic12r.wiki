### Overview
The PS3 Eye webcam contains a _4-element uniform linear array_ of microphones and supporting circuitry to give me 4 channels of sound over a USB cable. 
I'm not interested in the camera and will seek some way of powering it off while retaining access to the audio from the mics. 

I did some googling on sound analysis and fell into a wormhole .. so here goes.

Direction of Audio (DOA) can be determined mathematically by analysing the time/level difference of a sound reaching each microphone. Once DOA is established it is possible to _track_ that sound, separating it from the background noise. This can potentially be used to discriminate between simultaneous calls from birds of the same species for more accurate counting of individual birds.

I found there are a number of algorithms that implement _Signal Separation_ using linear mic arrays developed under the banner of _[SiSEC - a Community Based Signal Separation Evaluation Campaign](https://sisec.inria.fr/)_  

Periodically they publish test datasets (2-channel & 4-channel audio ) and researchers submit algorithms to extract individual conversations from a mixed up jumble of background noise and multiple sound sources. 
The reference mic setups used are like this:

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/DOA.png" width="400" />

The PS3 Mic Array is not as wide as the above however the same principles apply (I believe. If not then it would be possible to create a wider array by _spreading_ the PS3 mics wider with a bit of pipe, wire and solder.

Some example datasets and results from SiSEC can be found [on their Wiki](http://sisec2010.wiki.irisa.fr/tiki-indexa8a1.html?page=Source+separation+in+the+presence+of+real-world+background+noise)

Interesting stuff that may be useful down the track however the immediate focus is to get the audio-capture up and running so I dissected a camera _to see what's inside_  

### Images
<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/Cam.jpg" width="1024" />

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/CamFront.jpg" width="1024" />

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/CamBack.jpg" width="1024" />

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/CamMic1.jpg" width="1024" />

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/CamMic2.jpg" width="1024" />

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/CamCircuit1.jpg" width="1024" />

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/CamCircuit2.jpg" width="1024" />

### Useful Links

https://renatocunha.com/blog/2012/04/playstation-eye-audio-linux/

https://www.raspberrypi.org/forums/viewtopic.php?t=171631

https://www.raspberrypi.org/forums/viewtopic.php?t=181578

http://www.reid.ai/2009/11/ps3-eye-4-channel-audio-tests-on-ubuntu.html

https://www.behance.net/gallery/8955421/Hacking-Sony-PS3-Eye-Camera

OmniVision OV0538 Webcam Chip (used in PS3 Eye -  [Datasheet](https://github.com/geekstuffnz/rpic12r/blob/master/docs/datasheets/OV538-B88.pdf))





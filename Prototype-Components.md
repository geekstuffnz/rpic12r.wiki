### Prototype 01
<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/proto1.jpg" width="400" />
<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/Micrs.jpg" width="400" />

### Development Environment
We use Linux for development and Raspian OS for the runtime.

### Approach
* A Real Time Clock on the rPi UPS add-on board can be programmed to power-on the pi at a specified time in the future.
* Each time the pi boots it will:
  * Record Audio for a specified duration
  * Calculate *StartTime* for the next recording window (based on Dawn/Dusk time at the unit's location) and load that *StartTime* into the RTC on the UPS board
  * Perform a orderly shutdown on the pi
  * When *StartTime* is reached the pi is powered on and booted up
  * rinse and repeat
* Periodically visit the unit and retrieve the stored audio files for upload to the [Cacophony API Server](https://github.com/TheCacophonyProject/cacophony-api)

## Components
### Raspberry Pi
Using a rPi Model A+ with 512MB RAM and a 16GB disk running Raspian GNU/Linux 9
<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/rpiaplus.jpg" width="400" />

### Battery-backed UPS and Real-time Clock for Raspberry Pi
Using this UPS add-on board and two 3300mAh 18650 lithium batteries apparently gives 12+ hours runtime. The pi communicates with the RTC via I2C bus to allow us to set a _wake up time_ before we perform a orderly shutdown of the pi. When the _wake up time_ is reached, the pi is powered-on by the UPS board.
Guessing that additional batteries hooked up in parallel will increase runtime. Also have back-ordered a couple of boards from UK supplier that use LiFePo Batteries  (better in a couple of ways). 

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/rpiups.jpg" width="400" />

### PS3 Move Webcam with 4-Channel Spatial Microphone Array
While looking at USB microphone solutions google turned up this little beastie. The camera is only 640x480 (remember VGA) **_but_** this unit also contains 4 Directional Microphones capable of recording at 192kHz. This could work nicely as we are only interested in Audio, not the camera.
This gives us the option of capturing 4-channel spatial audio so theoretically we can record not only the individual birdsong but also determine the direction it came from.
The 4-channel audio can be mixed-down to stereo if required for existing processing pipelines.  

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/ps3eye.jpg" width="400" />

### IP66 Enclosure
It's Grey and it's Ugly, but it's weather-resistent. Might paint it Green to blend in better with the environment.

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/case.jpg" width="400" />

### Example Parts List
| Item        | Description           | Cost (NZ$)  |
| ------------- |:-------------| -----:|
|Raspberry Pi A+|Cut-down rPi with lower power requirements|$ 45|
|microSDHC Card|8GB SD card with Raspian OS|$ 15|
|PS3 Move Camera|USB Webcam (640x480) with 4-channel spatial microphone array. Second hand units readily available on TradeMe for 15-20 dollars|$ 20|
|rPi UPS board| power extension board with RTC and serial interface - AliExpress|$ 35|
|Batteries|2 x 18650 ~3000mah Li-Ion batteries for the UPS/RTC board|$ 40|
|Case|Sealed ABS Enclosure - 171 x 121 x 80mm|$ 27|
|Total||$ 182|






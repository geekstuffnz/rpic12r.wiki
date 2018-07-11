### Development Environment
We use Linux for devlopment and Raspian OS for the runtime.

### Approach
* The Real Time Clock on the rPi UPS board can be programmed to power-on the pi at a specified time in the future.
* Each time the pi boots it will:
  * Record Audio for a specified duration
  * Calculate *StartTime* for the next recording window (based on Dawn/Dusk time at the unit's location) and load that *StartTime* into the RTC on the UPS board
  * Perform a orderly shutdown on the pi
  * rinse and repeat
* Periodically visit the unit and retrieve the stored audio files for upload to the [Cacophony API Server](https://github.com/TheCacophonyProject/cacophony-api)

### Components
Raspberry Pi

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/rpiaplus.jpg" width="400" />

Battery-backed UPS and Real-time Clock for Raspberry Pi

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/rpiups.jpg" width="400" />

PS3 Move Webcam with 4-Channel Directional Microphones

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/ps3eye.jpg" width="400" />

IP66 Enclosure

<img src="https://github.com/geekstuffnz/rpic12r/blob/master/docs/images/case.jpg" width="400" />

### Example Parts List
| Item        | Description           | Cost (NZ$)  |
| ------------- |:-------------| -----:|
|Raspberry Pi A+|Cut-down rPi with lower power requirements|$ 45|
|microSDHC Card|8GB SD card with Raspian OS|$ 15|
|PS3 Move Camera|USB Webcam (640x480) with 4-channel spatial microphone array. Second hand units readily available on TradeMe|$ 20|
|rPi UPS board| power extension board with RTC and serial interface - AliExpress|$ 35|
|Batteries|2 x 18650 ~3000mah Li-Ion batteries for the UPS/RTC board|$ 40|
|Case|Sealed ABS Enclosure - 171 x 121 x 80mm|$ 27|
|Total||$ 182|






### Preparation
Canvas link: https://projectlab.engphys.ubc.ca/enph-253-2025/
YouTube: https://www.youtube.com/playlist?list=PLNJmVpWq3C_nD7WXQQ56TXzhJ-hVLkQMN
Soldering Lectures: https://www.youtube.com/playlist?list=PLNJmVpWq3C_kJP4KxrzyOaIGJqoMxI2vP

### Software Architecture

##### What needs to be done:
- PWM for DC motor driving --> esp32
- UART for arm servo control --> esp32
- PID for closed loop control --> esp32
- ML for computer vision --> not sure about capabilities of 
	- DO WE NEED IT???
		- **Absolutely** for teletubbies task
		- **Maybe** for placement tasks
		- We ~~probably~~ definitely need a raspberry pi. Even JUST for the CV points on teletubbies
- Environment perception 
	- The question is more like: **Are line detectors enough**
- GPIO for encoder data (raw squarewaves) intake (or we can use SPI but might be noisy) --> esp32

- We ~~probably~~ definitely need a raspberry pi. Even JUST for the CV points on teletubbies

##### Assuming we do:


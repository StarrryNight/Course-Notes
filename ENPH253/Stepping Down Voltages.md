![[Pasted image 20260507142551.png]]
- The thing with In/Out is the voltage regulator. A capatior is used to stabalize the regulator and filter out noise.
- It is splitted into 2 steps, because if we just step it down by 5.7 V its gonna overheat and throttle
- It is specifically writen on the datasheet to use 470nF
	- Adding capacitors because:
		- Inherently regulators causes switching artifacts and ripples
			- Capactior: I = C dV/dT
				- if dV/dT = high then it draws current
				- So when voltage is changing rapidly it draws current to absorb it.
				- Then the noise gets "dumped" into the capacitor instea d of moving forward
	

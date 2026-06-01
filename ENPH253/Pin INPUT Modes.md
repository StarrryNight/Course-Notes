for [[Arduino]]
![[Pasted image 20260507143849.png]]When switch is opened, pullup node voltage is Vdd, pulldown node voltage is ground, but pure INPUT has indeterminate.
- Reason is theorectically we can use our own resistor to pullup the voltage, but its better to use the provided ones 
![[Pasted image 20260507144511.png|697]]
In INPUT PULLUP, bluepill automatically connects the Vdd into an internal 3.3V rail, while pulldown connects to a ground rail. It is better to use pullup cuz we wont accidentally short the high voltage rail externally.
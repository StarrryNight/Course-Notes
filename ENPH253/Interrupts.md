![[Pasted image 20260507145437.png]]
Basically, call the function handle_interrupt, when the interruptpin is rising

Issue:
During [[Switch Bounce]] multiple interrupts will be called
Solution:
Use a [[Schmitt trigger]], so rising and falling thresholds are different
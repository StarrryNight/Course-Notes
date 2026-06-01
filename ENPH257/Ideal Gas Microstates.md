> How do we count state of ideal gases, if they are moving continuously in vx,vy, and vz?

We use quantization in quantum mechanics

## Electron in a box 
They can only have quantized wavelenghts of:
$\lambda_n = \frac{2L}{n}$
where n are integers
![[Pasted image 20260527174433.png]]

### In each direction:
They will have wavelength of
$\lambda_{nx} = \frac{2L}{n_x}$
$\lambda_{ny} = \frac{2L}{n_y}$
$\lambda_{nz} = \frac{2L}{n_z}$

In [[Quantum Mechanics]], $p = \frac{2\pi h }{\lambda}$, and $KE = \frac{p^2}{2m}$
combining gives:
$\frac{\pi^2 h^2(n_x^2+n_y^2+n_z^2)}{2mL^2}$
Total energy of all particles added together is the sigma sum of all particules:
$U = \sum\limits_{i=1}^N\frac{\pi^2 h^2(n_{xi}^2+n_{yi}^2+n_{zi}^2)}{2mL^2}$
This is equivalent to:
$U = \sum\limits_{i=1}^{3N}\frac{\pi^2 h^2n_{i}^2}{2mL^2}$
Rearranging gives:
$\frac{2mL^2U}{\pi h^2}=\sum\limits_{i=1}^{3N}n^2$
Simplify left side as $r^2$
$r^2=\sum\limits_{i=1}^{3N}n^2$
This is just finding the number of this in a 3d space:
![[Pasted image 20260527175549.png]]
We limit to only the positive quadrant so we don't double count flipped wavelengths
By calculating this (skipping the derivation), we get the multiplicity of a gas of N atoms, L^3 volume, and U internal energy to be :
$\frac{\pi^{3N/2}}{N!(3N/2-1)!}[\frac{L}{h}\sqrt{2mU}]^{3N-1}$

Use the [[Entropy]] equation, we get:
$S=Nk[\ln(\frac{V}{N}(\frac{4\pi mU}{3Nh^2})^{3/2})+\frac{5}{2}]$


- Bigger L means more energy can fit below maximum energy
- Bigger U means more energy to dstribute, forming more configurations.

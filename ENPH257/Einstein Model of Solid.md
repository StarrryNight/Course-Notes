There are two parameters:
1. Number of oscillators in the solid, N
2. Units of energy in the solid, q

> An Einstein solid is a collection of identical oscillators with quantized energy units
   These are harmonic oscillators, energy levels are discrete, but spacing is uniform (unlike atom energy levels)
	Now, we can use the concepts in [[Statistical Mechanics]] like microstates, macrostates, and multiplicity to analyse a solid.

### Single solid with N oscillators and q energy
The multiplicity of a state with N oscillators and q energy, is just the binomial of:
$\pmatrix{N+q-1\\ N-1}$

### Two solids, both with N oscillators and in total q energy
**We know the total energy of both solids must add up to q**
So let solid A has $a$ units of energy
$\pmatrix{N+a-1\\ N-1} * \pmatrix{N+(q-a)-1\\ N-1}$

## Because it is practically impossible to calculate these binomials, we use [[Stirling's approximation]], which allows us to approximate values of factorials


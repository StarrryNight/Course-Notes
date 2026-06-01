1. Draw first set of axis in common frame using $I$ and $J$
2. Draw second set of axis in rotational frame using $i$ and $j$, aligning it to the rotating body
3. Find out $\Omega$ and $\dot{\Omega}$ of the rotating body
4. Find a point we want to solve for. Usually, this point has a known or fixed vel/acc. Also, the relative motion on this point should either be fixed or simple.
5. Find a reference point in the rotating frame, where its relative velocity to A can be found
6. Use the velocity equation:
	1. $v_C = v_A+\omega\times r_{C/A} + (v_{C})_{rel}$
		Note that $(v_{C})_{rel}$ is in the rotating coordinates, while others are in the common frame
		2.  We need to transform $v_A$ and $\omega\times r_{C/A}$ into the rotational axis using the rotational coordinates (So computation of $v_C$ will be simple)
7. Do the same for acceleration equation:
	1. $a_C= a_A+\alpha\times r_{C/A} - \omega^2 r_{C/A}+ (a_C)_{rel}+2\omega\times(v_C)_{rel}$ 
	2. Same thing as velocity, Vc and Ac are in rotational frame, so we need to transform other variables into rotational frame using the rotational matrix for simpler calculations
8. Solve like normal
9. **Transform back to common frame ($i,j$ to $I, J$)**
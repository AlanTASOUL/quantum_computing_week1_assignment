# quantum_computing_week1_assignment
completed readme file and google collab file with all code in a sing le file attached

Task 1 – Understanding Quantum Computing (Theory)
1. Classical vs. quantum computing
Classical computing deals with bits and boolean algebra where quantum computing deals with qbits and boolean algebra along with gates.

2. What is a qubit?
A qubit is a two-level quantum system whose state is a unit vector in  C2 :
|ψ⟩=α|0⟩+β|1⟩,α,β∈C, |α|2+|β|2=1. 

3. Superposition
A qubit in superposition is a linear combination of the basis states, e.g. the equal superposition
|+⟩=|0⟩+|1⟩2–√=H|0⟩. 

4. Quantum measurement
Measurement extracts classical information from a quantum state. In the computational basis, measuring  |ψ⟩=α|0⟩+β|1⟩  gives outcome 0 with probability  |α|2  and 1 with probability  |β|2 . Afterwards the state collapses to the observed basis state ( |0⟩  or  |1⟩ ), so repeating the measurement gives the same result and the original amplitudes are lost.

5. Probability amplitude vs. measurement probability
The amplitude is a complex number ( α,β ) that carries magnitude and phase; amplitudes can be negative or complex and can interfere. The probability is a real number in [0,1] obtained by the Born rule  P(i)=|ci|2 . Different amplitudes (e.g.  +1/2–√  vs  −1/2–√ ) can give identical probabilities but behave differently under later gates.

6. Dirac notation
Dirac (bra-ket) notation writes vectors compactly. A ket  |⋅⟩  is a column vector and a bra  ⟨⋅|  its conjugate transpose.

|0⟩=(10) : the computational basis state "zero".
|1⟩=(01) : the computational basis state "one".
|ψ⟩ : a generic (arbitrary) quantum state, e.g.  α|0⟩+β|1⟩ .
Inner product  ⟨ϕ|ψ⟩  gives the overlap;  ⟨ψ|ψ⟩=1  for normalised states.

7. Why complex numbers?
Quantum amplitudes are complex because the phase of an amplitude,  eiφ , is physically meaningful: it controls interference.


## Key Results
- Given state: α = 1/√3, β = √(2/3); normalised; P(0) = 33.33 %, P(1) = 66.67 %
- H|0⟩ gives 50/50; 1,000 shots gave 485/515, 10,000 shots gave 4952/5048, converging to theory
- Bell state: statevector [0.707, 0, 0, 0.707]; probabilities [0.5, 0, 0, 0.5]; reduced-state purity 0.5 (entangled). Without CNOT, purity is 1 (product state)
- Qiskit and PennyLane produce identical Bell statevectors (`np.allclose` is True)


## How to Run
**Google Colab:** upload `quantum_week1_assignment.ipynb`, uncomment the `!pip install` line in the first code cell, then *Runtime → Run all*.

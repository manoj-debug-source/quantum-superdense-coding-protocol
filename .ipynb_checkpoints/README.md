Superdense Coding Protocol

Quantum Communication Using Qiskit

A quantum computing project implementing the Superdense Coding Protocol using Python and Qiskit. This project demonstrates how two classical bits of information can be transmitted using a single qubit with the help of quantum entanglement.

Project Overview

Superdense Coding is a quantum communication protocol that allows a sender (Alice) to communicate two classical bits to a receiver (Bob) by transmitting only one qubit.

The protocol uses a shared entangled Bell pair between Alice and Bob. Alice encodes her two-bit message using quantum gates and sends her qubit to Bob. Bob then performs a Bell-state measurement to recover the original message.

Objectives

* Understand quantum entanglement and Bell states.
* Implement the Superdense Coding protocol using Qiskit.
* Encode all four possible two-bit messages.
* Decode the transmitted messages using quantum measurements.
* Verify the protocol using quantum circuit simulation.

Technologies Used

* Python
* Qiskit
* Qiskit Aer
* Jupyter Notebook
* Matplotlib

Quantum Concepts

Concept	Description
Qubit	Basic unit of quantum information.
Superposition	A qubit can exist in a combination of quantum states.
Entanglement	Two qubits share a correlated quantum state.
Hadamard Gate (H)	Creates superposition.
Pauli-X Gate (X)	Performs a bit-flip operation.
Pauli-Z Gate (Z)	Performs a phase-flip operation.
CNOT Gate	Performs a controlled-NOT operation.
Measurement	Converts quantum information into classical bits.

Protocol Workflow

1. Entanglement Creation: Alice and Bob initially share an entangled Bell pair.
2. Message Encoding: Alice applies quantum gates based on the two-bit message.
3. Qubit Transmission: Alice sends her qubit to Bob.
4. Decoding: Bob applies CNOT and Hadamard gates.
5. Measurement: Bob measures both qubits to recover the original message.

Encoding Operations

Classical Message	Alice’s Operation
00	No operation (I)
01	Pauli-X (X)
10	Pauli-Z (Z)
11	Pauli-X followed by Pauli-Z (XZ)

Project Implementation

The implementation is available in:

densecoding.ipynb

The notebook contains the quantum circuit implementation, encoding and decoding operations, simulation, and measurement results.

Testing and Results

A four-message test bench was implemented to verify all possible two-bit messages.

* Messages tested: 00, 01, 10, 11
* Shots per message: 1,000
* Total simulation shots: 4,000

Experimental Results

Input Message	Decoded Message	Shots	Result
00	00	1,000	PASS
01	01	1,000	PASS
10	10	1,000	PASS
11	11	1,000	PASS

All four messages were successfully decoded in the simulation.

Repository Structure

quantum-superdense-coding-protocol/
│
├── densecoding.ipynb
├── README.md
└── Superdense_Coding_Quantum_Project.pptx

The presentation file is optional and can be added to the repository.

How to Run

1. Clone the repository:

git clone https://github.com/manoj-debug-source/quantum-superdense-coding-protocol.git

2. Navigate to the project directory:

cd quantum-superdense-coding-protocol

3. Install the required packages:

pip install qiskit qiskit-aer matplotlib jupyter

4. Launch Jupyter Notebook:

jupyter notebook

5. Open densecoding.ipynb and execute the cells.

Learning Outcomes

* Understanding quantum entanglement.
* Implementing quantum gates and circuits.
* Learning quantum communication protocols.
* Simulating quantum circuits using Qiskit Aer.
* Verifying quantum information encoding and decoding.

References

* Qiskit Textbook – Superdense Coding
* Qiskit Documentation

Author

Manoj K
BCA – Amity University Bengaluru

⸻

Developed as part of the Quantum Computing Virtual Internship.

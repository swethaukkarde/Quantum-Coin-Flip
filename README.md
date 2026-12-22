# Quantum-Coin-Flip
Quantum Coin Flip and Random Bit Generator using Qiskit
# Quantum Coin Flip / Random Bit Generator

## Project Overview
This project demonstrates quantum randomness using Qiskit. A Hadamard gate creates an equal superposition of quantum states, and measurement generates random binary outcomes.

## Objectives
- Understand quantum superposition and measurement.
- Build a one-qubit quantum coin-flip circuit.
- Simulate 1,000 measurement shots.
- Analyze measurement counts and probabilities.
- Generate 4-bit random numbers and convert binary values into decimal numbers.

## Technologies Used
- Python 3.10+
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## Implementation

**1. Quantum Coin Flip**
- Create a one-qubit, one-classical-bit circuit.
- Apply a Hadamard gate.
- Measure the qubit.

**2. Simulation and Probability Analysis**
- Execute 1,000 shots.
- Calculate the frequency of 0 and 1.
- Visualize the results using a bar chart.
- Compare observed probabilities with the expected 50/50 distribution.

**3. Four-Bit Random Number Generator**
- Create a four-qubit circuit.
- Apply Hadamard gates to all four qubits.
- Measure all qubits.
- Convert generated binary strings into decimal numbers (0–15).

## Results
The one-qubit simulation demonstrated an approximately 50/50 distribution of measurement outcomes.

The four-qubit simulation generated binary strings and their corresponding decimal values.

## Key Concepts
- Superposition
- Hadamard Gate
- Measurement Collapse
- Quantum Randomness
- Uniform Distribution
- Binary-to-Decimal Conversion

## Conclusion
This project demonstrates how quantum superposition and measurement can generate random binary outcomes. It also illustrates how multiple qubits can generate multi-bit random numbers using Qiskit simulation.

## Repository Contents
- Jupyter Notebook – Complete Python implementation and outputs.
- PPT – Project presentation.
- Evidence PDF – Execution screenshots.
- README.md – Project documentation.

## How to Run
1. Open the notebook in Google Colab.
2. Install the required libraries:

   `pip install qiskit qiskit-aer matplotlib`

3. Execute all notebook cells in order.
4. Review the circuit diagrams, measurement results, graphs and generated random numbers.

## Tools
Python, Qiskit, Qiskit Aer, Matplotlib and Google Colab.

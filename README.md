# BB84 Quantum Key Distribution Protocol Simulation

## Overview

This project implements a simulation of the BB84 Quantum Key Distribution (QKD) protocol using Qiskit and Qiskit Aer. The simulation demonstrates how quantum mechanics can be used to establish a secure cryptographic key between two communicating parties, Alice and Bob.

The project investigates two scenarios:

1. Secure communication without an eavesdropper.
2. Communication in the presence of an intercept-resend eavesdropper (Eve).

The impact of eavesdropping is quantified using the Quantum Bit Error Rate (QBER), illustrating one of the fundamental security advantages of quantum cryptography.

---

## Background

BB84, proposed by Charles Bennett and Gilles Brassard in 1984, is the first quantum key distribution protocol. It exploits the principles of quantum superposition and measurement disturbance to detect unauthorized interception of quantum information.

In the protocol:

- Alice encodes classical bits into quantum states.
- Bob measures the received qubits using randomly chosen bases.
- Alice and Bob publicly compare measurement bases.
- Bits measured in matching bases are retained to form the sifted key.
- An elevated QBER indicates potential eavesdropping.

---

## Features

- BB84 protocol simulation using Qiskit
- Random basis selection for Alice and Bob
- Quantum circuit generation for qubit transmission
- Sifted key extraction
- Quantum Bit Error Rate (QBER) calculation
- Intercept-resend attack simulation
- Visualization of protocol performance
- Example quantum circuit diagrams

---

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Protocol Workflow

### 1. Alice's Preparation

Alice randomly generates:

- A sequence of classical bits
- A sequence of measurement bases

Encoding rules:

| Basis | Bit | Quantum State |
|---------|---------|---------|
| Z | 0 | \|0⟩ |
| Z | 1 | \|1⟩ |
| X | 0 | \|+⟩ |
| X | 1 | \|−⟩ |

---

### 2. Bob's Measurement

Bob independently chooses random measurement bases:

- Z basis
- X basis

Measurements performed in the correct basis recover Alice's bit with certainty.

---

### 3. Basis Reconciliation

Alice and Bob publicly compare basis choices.

Only positions where both used the same basis are retained.

These retained bits form the **sifted key**.

---

### 4. Eavesdropping Detection

An eavesdropper (Eve) performs an intercept-resend attack:

1. Intercepts each qubit.
2. Measures it in a random basis.
3. Resends a replacement qubit to Bob.

Incorrect basis choices by Eve disturb the quantum state and introduce errors that increase the QBER.

---

## Quantum Bit Error Rate (QBER)

QBER is calculated as: QBER = Number of Mismatched Bits / Sifted Key Length


## Project Structure


Expected results:

| Scenario | Expected QBER |
|-----------|--------------|
| No Eve | ≈ 0% |
| Intercept-Resend Eve | ≈ 25% |

A QBER significantly above zero indicates potential eavesdropping.

---

## Example Results

### Without Eve

- Alice and Bob obtain identical sifted keys.
- QBER remains close to 0%.

### With Eve

- Measurement disturbance introduces errors.
- QBER approaches the theoretical value of approximately 25%.
- Alice and Bob can detect the presence of an eavesdropper.

---

## Visualizations

The notebook generates:

- Quantum circuit diagrams
- QBER comparison plots
- Sifted key length comparisons
- Alice and Bob key comparisons

These visualizations help illustrate the security mechanism behind BB84.

---

## Installation

pip install qiskit qiskit-aer numpy matplotlib jupyter



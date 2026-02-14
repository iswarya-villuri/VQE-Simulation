Check Live Demo of this project from here : https://qiskitsimulation.streamlit.app/
# VQE Simulation using Qiskit

## 📌 Overview

This project implements the **Variational Quantum Eigensolver (VQE)** algorithm using Qiskit to estimate the ground state energy of a quantum system.

VQE is a hybrid quantum-classical algorithm used in quantum chemistry and optimization problems. It leverages parameterized quantum circuits (ansatz) and classical optimization techniques to approximate eigenvalues of a Hamiltonian.

---

## 🧠 What is VQE?

The Variational Quantum Eigensolver works by:

1. Preparing a parameterized quantum state (Ansatz)
2. Measuring the expectation value of the Hamiltonian
3. Using a classical optimizer to update parameters
4. Iterating until minimum energy is reached

This hybrid approach reduces quantum circuit depth and makes VQE suitable for NISQ devices.

---

## 🎯 Problem Statement

This simulation estimates the **ground state energy** of a molecular Hamiltonian (e.g., Hydrogen molecule H₂).

The goal is to:

- Construct the Hamiltonian
- Design an ansatz circuit
- Optimize parameters
- Converge to minimum energy

---

## ⚙️ Tech Stack

- Python
- Qiskit
- NumPy
- Matplotlib

---

## 🔬 Methodology

- Constructed molecular Hamiltonian using Qiskit
- Designed parameterized ansatz circuit
- Used classical optimizer (COBYLA,SPSA)
- Measured expectation values
- Plotted energy convergence graph

---

## 📊 Results

- Successfully approximated ground state energy
- Observed convergence over iterations
- Demonstrated hybrid quantum-classical optimization

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/iswarya-villuri/VQE-Simulation.git
cd VQE-Simulation
2. Install dependencies
pip install qiskit numpy matplotlib
3. Run the script
python vqe.py
🚀 Future Improvements
Implement hardware execution on real quantum backend
Compare different optimizers (SPSA, Adam)

Extend to larger molecular systems

Add noise simulation

📚 References
Qiskit Documentation
Variational Quantum Eigensolver research papers

👩‍💻 Author
Iswarya Villuri
B.Tech - Artificial Intelligence & Data Science

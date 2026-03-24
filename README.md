# Grover's Quantum Search Algorithm — Built with Qiskit

An original implementation of **Grover's Quantum Search Algorithm** leveraging the [Qiskit](https://qiskit.org/) library, showcasing the remarkable quadratic advantage in searching unsorted databases (O(√N) versus O(N) classically).

---

## Project Summary

This project, housed in `Avanish_Chandra_Final_Project.ipynb`, constructs and runs a full Grover's algorithm quantum circuit using a 10-qubit setup. It explores a vast space of **2¹⁰ = 1024** potential states to locate four specific target states, with results visualized through probability distributions at various iteration levels.

### Understanding Grover's Algorithm

Grover's algorithm represents a groundbreaking quantum search technique that locates marked entries within an unordered collection of *N* elements in just **O(√N)** operations, a stark improvement over the classical **O(N)** requirement. The process involves iterative application of two core transformations:

1. **Phase Oracle** — Inverts the sign of the desired states' amplitudes.
2. **Diffusion Operator** — Enhances the amplitude of marked states through mean inversion.

---

## Core Elements

| Element | Role | Explanation |
|---|---|---|
| `create_phase_oracle(marked_states, num_qubits)` | Phase Inversion Oracle | Identifies target states by negating their quantum phase (\|ψ⟩ → −\|ψ⟩) via multi-controlled X operations. |
| `create_diffusion_operator(num_qubits)` | Amplitude Diffusion | Executes the Grover diffusion: H → X → multi-controlled Z → X → H, increasing marked state probabilities. |
| Primary Circuit | Complete Grover Cycle | Initiates with Hadamard superposition, applies oracle and diffusion repeatedly, and concludes with qubit measurements. |

---

## Simulation Settings

| Setting | Configuration |
|---|---|
| Qubit Count | 10 |
| Total States | 1024 |
| Target States | `"0110011010"`, `"1101010001"`, `"1010101010"`, `"0000011111"` |
| Algorithm Iterations | 1, 3, 5, 10 |
| Measurement Samples | 2048 |
| Quantum Simulator | Qiskit Aer (`AerSimulator`) |

---

## Operational Flow

1. **Setup** — Qubits start in \|0⟩ state. Hadamard transformations generate uniform superposition over 1024 computational basis states.
2. **Oracle Application** — The phase oracle modifies the signs of target state amplitudes.
3. **Diffusion Process** — The diffusion operator performs amplitude inversion around the average, elevating target state likelihoods.
4. **Iteration** — Oracle and diffusion steps repeat for the specified number of cycles.
5. **Observation** — Qubits undergo measurement, with outcomes tallied across 2048 trials.
6. **Analysis** — Probability histograms illustrate measurement patterns for each iteration scenario.

---

## Anticipated Outcomes

- **Single Iteration** — Target states exhibit elevated probabilities compared to unmarked states.
- **Three Iterations** — Target states demonstrate substantial probability growth.
- **Five Iterations** — Approaching peak amplification for the specified target count.
- **Ten Iterations** — Probabilities may fluctuate owing to the algorithm's cyclical behavior, underscoring the need for optimal iteration selection (roughly √(N/M), with N as state space and M as target quantity).

---

## System Prerequisites

- Python 3.8 or newer
- [Qiskit](https://pypi.org/project/qiskit/) quantum computing framework
- [Qiskit Aer](https://pypi.org/project/qiskit-aer/) simulator
- [Matplotlib](https://pypi.org/project/matplotlib/) plotting library

### Installation Guide

```bash
pip install -r requirements.txt
```

Alternatively, install individually:

```bash
pip install qiskit qiskit-aer matplotlib
```

---

## Getting Started

```bash
jupyter notebook Avanish_Chandra_Final_Project.ipynb
```

Execute cells in order. The notebook performs:
1. Package installation (as required).
2. Library imports.
3. Definition of phase oracle and diffusion operator circuits.
4. Construction and simulation of Grover's algorithm across 1, 3, 5, and 10 iterations.
5. Presentation of measurement histograms per iteration.

---

## File Organization

- `Avanish_Chandra_Final_Project.ipynb`: Primary Jupyter notebook with Grover's algorithm implementation and execution.
- `requirements.txt`: Python package dependencies for the project.
- `README.md`: Project documentation and instructions.
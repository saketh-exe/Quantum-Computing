# Deutsch-Jozsa Algorithm: Unitary Discrimination Framework

A comprehensive implementation and visualization of the Deutsch-Jozsa quantum algorithm using Qiskit, demonstrating quantum advantage in function classification through unitary discrimination.

## Overview

The **Deutsch-Jozsa algorithm** is one of the first quantum algorithms to demonstrate exponential speedup over classical computation. It solves the problem of distinguishing between two classes of Boolean functions:

- **Constant functions**: Always return 0 or always return 1, regardless of input
- **Balanced functions**: Return 0 for exactly half the inputs and 1 for the other half

### Quantum Advantage

- **Quantum approach**: Requires only **1 oracle query** to determine the function type with certainty
- **Classical approach**: Requires up to **2^(n-1) + 1 queries** in the worst case (where n is the number of input bits)

For a 4-bit input (as implemented in this notebook), a classical algorithm would need up to 9 queries, while the quantum algorithm needs only 1.

## Algorithm Description

### Core Mechanism

The algorithm leverages quantum parallelism and interference to extract global properties of the function without evaluating all possible inputs. The key steps are:

1. **Initialization**: Prepare input qubits in uniform superposition |+⟩^⊗n and target qubit in state (|0⟩-|1⟩)/√2
2. **Oracle Application**: Apply the black-box function as a quantum oracle: |x⟩|y⟩ → |x⟩|y ⊕ f(x)⟩
3. **Interference**: Apply Hadamard gates to create interference patterns
4. **Measurement**: Measure input qubits to determine function classification

### Decision Rule

After the final Hadamard transform:
- **P(|0000⟩) ≈ 1.0** → Function is **CONSTANT**
- **P(|0000⟩) ≈ 0.0** → Function is **BALANCED**

## Implementation Details

### Oracle Types Implemented

This notebook implements three oracle types:

1. **constant_0**: f(x) = 0 for all x (no operation on target qubit)
2. **constant_1**: f(x) = 1 for all x (X gate on target qubit)
3. **balanced_parity**: f(x) = x₀ ⊕ x₁ ⊕ x₂ ⊕ x₃ (CNOT from each input to target)

### Configuration

- **Input qubits**: 4 (supports 2^4 = 16 possible input states)
- **Total qubits**: 5 (4 input + 1 target)
- **Measurement shots**: 2048 per oracle
- **Backend**: Qiskit AerSimulator (statevector simulation)

## Features

### 1. Quantum Circuit Construction
- Modular oracle builder functions for constant and balanced oracles
- Proper initialization with Hadamard gates
- Phase kickback mechanism using auxiliary qubit

### 2. State Visualization
- **State city plots** at three critical stages:
  - After initialization (uniform superposition)
  - After oracle application (phase-modified states)
  - After final Hadamard transform (interference result)
- Visualization of input register only (target qubit traced out)

### 3. Measurement Analysis
- Histogram plots of measurement outcomes
- Probability calculation for all-zero input state
- Automated classification (CONSTANT vs BALANCED)

### 4. Quantum State Analysis
- Pairwise overlap computation between final states
- Orthogonality verification (|⟨ψ_A | ψ_B⟩|² ≈ 0 for different oracle types)
- Heatmap visualization of state overlaps
- Demonstrates perfect distinguishability of quantum states

## Requirements

```python
qiskit >= 1.0.0
qiskit-aer >= 0.13.0
matplotlib >= 3.5.0
numpy >= 1.21.0
```

## Installation

```bash
pip install qiskit qiskit-aer matplotlib numpy
```

## Usage

1. Open `deutsch_jozsa_demo.ipynb` in Jupyter Notebook or JupyterLab
2. Run all cells sequentially to execute the complete demonstration
3. Observe the visualizations and analysis outputs

The notebook is structured to be self-contained and educational, with detailed explanations in markdown cells.

## Key Results

### Expected Outcomes

| Oracle Type | P(|0000⟩) | Classification |
|-------------|-----------|----------------|
| constant_0 | ≈ 1.0000 | CONSTANT |
| constant_1 | ≈ 1.0000 | CONSTANT |
| balanced_parity | ≈ 0.0000 | BALANCED |

### State Overlap Analysis

The pairwise overlaps between final quantum states demonstrate:
- **Self-overlap**: 1.000 (perfect correlation)
- **Cross-oracle overlap**: ≈ 0.000 (orthogonal states)
- This orthogonality enables perfect discrimination with single measurement

## Theoretical Foundation

### Why It Works

1. **Quantum Parallelism**: The input superposition allows simultaneous evaluation of f(x) for all possible x values
2. **Phase Kickback**: The oracle encodes function information into quantum phases without destroying superposition
3. **Quantum Interference**: Final Hadamard gates create constructive/destructive interference based on function type
4. **Measurement Collapse**: Single measurement reveals global property (constant vs balanced) with certainty

### Mathematical Framework

The algorithm exploits the unitary discrimination principle:
- Different oracle types produce orthogonal final quantum states
- Orthogonal states can be perfectly distinguished by appropriate measurement basis
- The computational basis measurement on the input register is sufficient for classification

## Visualization Guide

### State City Plots

- **Buildings**: Represent probability amplitudes of basis states
- **Height**: Indicates measurement probability
- **Color**: Encodes quantum phase information

### Three Stages

1. **After Initialization**: Equal probability across all states (uniform distribution)
2. **After Oracle**: Modified phases, probability distribution largely unchanged
3. **After Final Hadamards**: Interference concentrates/disperses probability at |0000⟩

## Educational Value

This notebook is ideal for:
- Understanding quantum algorithm design principles
- Visualizing quantum state evolution
- Learning about quantum advantage and speedup
- Exploring quantum measurement and state discrimination
- Teaching quantum computing concepts with practical examples

## Extensions and Modifications

The code can be easily extended to:
- Test additional oracle types (e.g., other balanced functions)
- Vary the number of input qubits (n)
- Implement on real quantum hardware (with error mitigation)
- Add noise models to simulate realistic quantum devices
- Compare with classical algorithm implementations

## References

- **Original Paper**: D. Deutsch and R. Jozsa, "Rapid solution of problems by quantum computation," *Proceedings of the Royal Society of London A*, 1992
- **Qiskit Documentation**: [https://qiskit.org/](https://qiskit.org/)
- **Quantum Computing Theory**: Nielsen & Chuang, "Quantum Computation and Quantum Information"

## License

This project is provided for educational purposes. Feel free to use, modify, and distribute with appropriate attribution.


## Acknowledgments

- Built with Qiskit open-source quantum computing framework
- Inspired by foundational work in quantum algorithm design
- Part of quantum computing education initiative

---

*Last updated: October 2025*

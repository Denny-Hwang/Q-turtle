---
title: "Hello, Quantum World!"
date: 2025-01-01
draft: false
description: "A feature test post — verifying KaTeX math, Mermaid diagrams, code highlighting, and custom shortcodes."
tags: ["quantum-computing", "qiskit", "test"]
categories: ["fundamentals"]
series: []
math: true
---

Welcome to **Q-turtle**! This post is a quick feature test to make sure everything works: math rendering, diagrams, syntax highlighting, and custom shortcodes.

## Quantum State Notation

A single qubit can exist in a **superposition** of the computational basis states. We write:

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle$$

where $\alpha, \beta \in \mathbb{C}$ and the normalization constraint holds: $|\alpha|^2 + |\beta|^2 = 1$.

### Born Rule

When we measure the qubit in the computational basis, the probability of each outcome is given by the **Born rule**:

$$P(|0\rangle) = |\alpha|^2, \qquad P(|1\rangle) = |\beta|^2$$

For example, if $|\psi\rangle = \frac{1}{\sqrt{2}}|0\rangle + \frac{1}{\sqrt{2}}|1\rangle$, then each outcome has probability $\frac{1}{2}$.

## Quantum Circuit: Bell State

Here's a simple quantum circuit that creates a Bell state (maximally entangled pair):

```mermaid
graph LR
    A["|0⟩"] -->|H| B["H gate"]
    C["|0⟩"] --> D["—"]
    B -->|control| E["CNOT"]
    D -->|target| E
    E --> F["Measure"]
    F --> G["00 or 11"]
```

## Qiskit: Hello World

Let's create a Bell state using Qiskit:

```python
from qiskit import QuantumCircuit
from qiskit_aer import AerSimulator
from qiskit.visualization import plot_histogram

# Create a 2-qubit circuit
qc = QuantumCircuit(2, 2)

# Apply Hadamard to qubit 0
qc.h(0)

# Apply CNOT with qubit 0 as control, qubit 1 as target
qc.cx(0, 1)

# Measure both qubits
qc.measure([0, 1], [0, 1])

print(qc.draw())
#      ┌───┐     ┌─┐
# q_0: ┤ H ├──■──┤M├───
#      └───┘┌─┴─┐└╥┘┌─┐
# q_1: ────┤ X ├─╫─┤M├
#           └───┘ ║ └╥┘
# c: 2/══════════╩══╩═
#                 0  1

# Run on simulator
simulator = AerSimulator()
result = simulator.run(qc, shots=1024).result()
counts = result.get_counts()

print(counts)
# Expected: {'00': ~512, '11': ~512}
```

The Bell state $|\Phi^+\rangle = \frac{1}{\sqrt{2}}(|00\rangle + |11\rangle)$ produces correlated measurement outcomes — you'll only ever see `00` or `11`, never `01` or `10`.

## Paper Card Example

{{< paper-card
  title="Quantum Supremacy Using a Programmable Superconducting Processor"
  authors="Arute et al. (Google AI Quantum)"
  arxiv="1910.11333"
  year="2019"
  difficulty="advanced"
>}}

## Quantum vs Classical Comparison

{{< versus col1="Quantum" col2="Classical" col1Color="#6366f1" col2Color="#f59e0b" >}}
<tr>
  <td style="padding: 0.5rem 1rem; border-bottom: 1px solid var(--color-neutral-200);">Parallelism</td>
  <td style="padding: 0.5rem 1rem; text-align: center; border-bottom: 1px solid var(--color-neutral-200);">Exponential (superposition)</td>
  <td style="padding: 0.5rem 1rem; text-align: center; border-bottom: 1px solid var(--color-neutral-200);">Linear (multi-threading)</td>
</tr>
<tr>
  <td style="padding: 0.5rem 1rem; border-bottom: 1px solid var(--color-neutral-200);">Error Rate</td>
  <td style="padding: 0.5rem 1rem; text-align: center; border-bottom: 1px solid var(--color-neutral-200);">~10⁻³ per gate (NISQ era)</td>
  <td style="padding: 0.5rem 1rem; text-align: center; border-bottom: 1px solid var(--color-neutral-200);">~10⁻¹⁵ per operation</td>
</tr>
<tr>
  <td style="padding: 0.5rem 1rem; border-bottom: 1px solid var(--color-neutral-200);">Best For</td>
  <td style="padding: 0.5rem 1rem; text-align: center; border-bottom: 1px solid var(--color-neutral-200);">Factoring, simulation, optimization</td>
  <td style="padding: 0.5rem 1rem; text-align: center; border-bottom: 1px solid var(--color-neutral-200);">General-purpose computing</td>
</tr>
<tr>
  <td style="padding: 0.5rem 1rem;">Maturity</td>
  <td style="padding: 0.5rem 1rem; text-align: center;">Early / NISQ</td>
  <td style="padding: 0.5rem 1rem; text-align: center;">Decades of optimization</td>
</tr>
{{< /versus >}}

## What's Next

This was just a feature test. In upcoming posts, we'll explore:

- **Quantum gates** — the building blocks of quantum circuits
- **Grover's algorithm** — searching faster than classical
- **Real hardware experiments** — running circuits on IBM Quantum

Stay tuned!

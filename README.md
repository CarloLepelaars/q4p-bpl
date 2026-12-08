# q4p-bpl

Quantum Computing for Programmers in native [BasedPL](https://github.com/AnswerDotAI/basedpl) using [`skq-bpl`](https://github.com/CarloLepelaars/skq-bpl).

## Setup

```bash
pip install git+https://github.com/CarloLepelaars/skq-bpl.git
```

In Jupyter or SolveIt, every notebook starts with:

```python
%load_ext skq_bpl
```

## Course Notebooks

| Lesson | Notebook | Topics |
|---|---|---|
| Basics | [`basics_nbs/complex.ipynb`](basics_nbs/complex.ipynb) | Complex numbers, polar/exponential form, complex conjugate, dagger |
| 00 | [`nbs/00-why.ipynb`](nbs/00-why.ipynb) | Superposition, interference, entanglement, and BPL overview |
| 00b | [`nbs/00b-marbles.ipynb`](nbs/00b-marbles.ipynb) | Guessing marbles in a vase with Grover's algorithm |
| 01 | [`nbs/01-the-qubit.ipynb`](nbs/01-the-qubit.ipynb) | Qubits, Bra-Ket notation, Bloch sphere (`•svg`), Born measurement |
| 02 | [`nbs/02-gates.ipynb`](nbs/02-gates.ipynb) | Pauli gates, unitarity, Clifford group, $T$ gate, rotations |
| 03 | [`nbs/03-multi.ipynb`](nbs/03-multi.ipynb) | Bell & GHZ states, OpenQASM 2.0, Toffoli, classical logic, `SWAP`, `CSwap` |
| 04 | [`nbs/04-deutsch.ipynb`](nbs/04-deutsch.ipynb) | Deutsch, Deutsch-Jozsa, and Bernstein-Vazirani algorithms |
| 05 | [`nbs/05-grover.ipynb`](nbs/05-grover.ipynb) | Grover's search walkthrough, heatmaps, and optimal iterations |
| 06 | [`nbs/06-shor.ipynb`](nbs/06-shor.ipynb) | QFT, Quantum Phase Estimation, order finding, and Shor's algorithm |

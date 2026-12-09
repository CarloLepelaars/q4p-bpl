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
| Basics | [`basics_nbs/complex.ipynb`](basics_nbs/complex.ipynb) | Complex numbers, polar & exponential form, complex conjugate, dagger (`†`) |
| 00 | [`nbs/00-why.ipynb`](nbs/00-why.ipynb) | Motivation, superposition, interference, entanglement, and why BasedPL + `skq-bpl` |
| 00b | [`nbs/00b-marbles.ipynb`](nbs/00b-marbles.ipynb) | Top-down preview: guessing marbles in a vase with Grover's algorithm |
| 01 | [`nbs/01-the-qubit.ipynb`](nbs/01-the-qubit.ipynb) | Qubits, Bra-Ket notation, $X$ gate, Bloch sphere (`•svg`), Born measurement, qutrits |
| 02 | [`nbs/02-gates.ipynb`](nbs/02-gates.ipynb) | Pauli gates, unitarity, Clifford group ($H, S, CX$), $T$ gate, rotations ($R_X, R_Y, R_Z, R$) |
| 03 | [`nbs/03-multi.ipynb`](nbs/03-multi.ipynb) | Parallel layers (`⨂`), Bell & GHZ states, OpenQASM 2.0, Toffoli & classical logic, `SWAP`, `CSwap` |
| 04 | [`nbs/04-deutsch.ipynb`](nbs/04-deutsch.ipynb) | Query model, phase kickback, Deutsch, Deutsch-Jozsa, and Bernstein-Vazirani |
| 05 | [`nbs/05-grover.ipynb`](nbs/05-grover.ipynb) | Grover's search walkthrough, matrix heatmaps, optimal $t$ & unknown-$M$ heuristic |
| 06 | [`nbs/06-shor.ipynb`](nbs/06-shor.ipynb) | QFT, Quantum Phase Estimation, modular multiplication, order finding, and Shor's algorithm |

# Quantum-Dot Cellular Automata (QCA): Implementing the Cellular Automaton Idea in Hardware

A short presentation for a course on Formal Languages and Abstract Machines.
It explains how the cellular automaton idea can be built in real hardware with quantum-dot cellular automata (QCA), what has been shown in the lab, and what is still open.

## Contents

The slides are in `QCA_Presentation.pdf` (12 slides, English).

| # | Slide | Main idea |
|---|---|---|
| 1 | Cover | Topic and why I chose it |
| 2 | Can information move without current? | Current produces heat; QCA carries information by electron arrangement (tap water vs. dominoes) |
| 3 | One cell, two states | Four quantum dots, two electrons, two diagonals = 0 and 1 (polarization) |
| 4 | Wire | Each cell copies its neighbor, like a row of dominoes |
| 5 | Is this really a cellular automaton? | Grid, states, neighbor rule; in QCA the rule comes from physics |
| 6 | Three-input majority gate | Majority vote; fixing one input gives AND or OR |
| 7 | Clock zones | Four phases (relax, switch, hold, release), pipeline |
| 8 | Experimental status | Single cells and basic gates measured in the lab; no circuit-scale system |
| 9 | Rule 110 in QCA | Rule 110 is Turing complete; a QCA design was checked in simulation |
| 10 | Limits and open questions | Not a quantum computer; energy claims; low temperature and fabrication |
| 11 | Summary | Three takeaways |
| 12 | Sources | References |

## Key points

- QCA stores a bit in the position of two electrons inside a four-dot cell, not in an electric current.
- Cells next to each other copy or combine states because electrons repel each other and the system settles in the lowest-energy arrangement.
- A majority gate gives AND and OR, so QCA can compute. Clock zones keep the work in order.
- QCA is inspired by cellular automata, but it is not exactly one: the rule comes from physics, not from a rule table.
- Limits: QCA is classical computing (not a quantum computer). Low-energy claims rest mostly on theory and simulation. Working cells run at very low temperature, and there is no circuit-scale system yet.

## Sources

1. Lent, Tougaw (1997). A Device Architecture for Computing with Quantum Dots. Proc. IEEE 85(4), 541-557.
2. Lent, Snider (2014). The Development of Quantum-Dot Cellular Automata. In: Field-Coupled Nanocomputing, Springer, 3-20.
3. Amlani et al. (1999). Digital Logic Gate Using Quantum-Dot Cellular Automata. Science 284, 289-291.
4. Tougaw, Will (2020). Designing a Turing-complete cellular automata system using quantum-dot cellular automata. J. Comput. Electron. 19, 1337-1343.
5. Sill Torres, Niemann, Wille, Drechsler (2018). Near Zero-Energy Computation Using Quantum-dot Cellular Automata. arXiv:1811.03894.
6. Cook (2004). Universality in Elementary Cellular Automata. Complex Systems 15, 1-40.

## Notes

- For some of the sources I read the abstract and the main parts, not every detail.
- The finite-array remark on the Rule 110 slide (a real array is finite, while the theory assumes unlimited space and time) is my own interpretation.
- I used an AI assistant to help edit the English and check the content. The ideas and explanations are my own, and I prepared the presentation so that I can explain every slide.

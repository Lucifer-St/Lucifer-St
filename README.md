# Lucifer-St

I work on computational mathematics and Lean proofs. Here is one experiment you can run in your browser.

### How many states does a machine need?

[![A binary tape encoding the pair 7 + 3. The 19-state machine reaches 10 + 2 in 301 moves.](https://raw.githubusercontent.com/Lucifer-St/goldbach-machine-lab/v2.0.0/assets/tape.svg)](https://lucifer-st.github.io/turing-machine-playground/?lang=en)

A 17-state machine runs **11,508,491 moves** before stopping at 98. But 98 = 79 + 19. [Inspect the failure](https://lucifer-st.github.io/turing-machine-playground/?lang=en&case=halt), then try the 19-state machine and explore what its Lean proof guarantees.

- [Goldbach Machine Lab](https://github.com/Lucifer-St/goldbach-machine-lab) · [Lean proofs](https://github.com/Lucifer-St/goldbach-machine-lab/tree/v2.0.0/formal) · [Technical report](https://lucifer-st.github.io/goldbach-machine-lab/report/Goldbach-Machine-Lab.html) · [中文报告](https://lucifer-st.github.io/goldbach-machine-lab/report/Goldbach-Machine-Lab-ZH.html)
- [Turing Trace Minimizer](https://github.com/Lucifer-St/turing-trace-minimizer) · Check why 17 states with a spare halt cell can copy 1,025 moves of a fixed trace but fail at 1,026.
- [Turing Machine Playground](https://github.com/Lucifer-St/turing-machine-playground) · [Launch](https://lucifer-st.github.io/turing-machine-playground/?lang=en) · [中文体验](https://lucifer-st.github.io/turing-machine-playground/?lang=zh) · [Offline kit](https://github.com/Lucifer-St/turing-machine-playground/releases/tag/v1.0.0)

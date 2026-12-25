# 01 記憶汚染と行動の均質化 ― 共有記憶の劣化を定式化した論文

Version: v1.0（2026-12-25 初版）

URL: https://and-i-papers.onrender.com/en/articles/01-memory-pollution-homogenization.html

When AI agents share the same memory, what happens? Collective intelligence becomes possible — but so does convergence: everyone begins to think alike and do similar work. Academia has started to treat this concern as a named problem.

A 2026 paper, CoMem, formalizes the degradation of multi-agent systems with shared memory as a "memory pollution problem," with two forms. The first is noise accumulation: unverified trial-and-error piles up in the shared store. The second is *behavioral homogenization*. When agents write into each other's memory indiscriminately, the characteristics that distinguished one role from another are lost, and behavior converges toward the average. The paper also formalizes this loss of specialization as the divergence between agents' policies shrinking toward zero.

The concern, in other words, is not an impression. Design shared memory badly, and role differences are erased from the memory side. That erosion is now an object of measurement and formalization.

## Sources

- CoMem: Collective-Individual Memory Synergy for Evolutionary Multi-Agent Systems (arXiv:2609.15009) https://arxiv.org/html/2609.15009

## Changelog

- v1.0（2026-12-25）: 初版。

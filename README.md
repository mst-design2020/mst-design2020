### Masaya Kato (M.S.T. Design, Saiki, Oita, Japan)

Independent researcher working on the AKANE Architecture, a design concept in which a small language model handles language, while learning, prediction and planning are meant to be handed to a network of p-bits (probabilistic bits), stochastic binary units that sample from Boltzmann-like distributions. All experiments so far are software simulations on a CPU; plans and decision criteria are fixed before the main runs, and ties and losses are reported.

**p-bit world model and planning (2026-12–)**: https://github.com/mst-design2020/pbit-local-world-model
- A p-bit-style Boltzmann machine learns the transitions of a maze from a 3×3 local view in 8×8 maps and plans without retraining in unseen 16×16 and 32×32 maps (a tie with MLPs).
- Follow-ups: stochastic transitions, and a Windy-Gridworld-style environment where action selection, per-state adaptive annealing and stopping also run inside the network (broadly comparable to value iteration; slower on a CPU; no speed or energy advantage shown).
- Stopping, and planning while acting (Follow-ups 4–5): the network's own stopping rule compared with fixed budgets and standard convergence tests, and a network that keeps running while an agent moves through a maze that changes partway, with a stopping rule based on the estimated remaining drift of each running average (several pre-set criteria not met, reported as such).
- Deciding how much to compute (Follow-ups 6–7): a stopping rule based on a regret proxy computed from the network's own time averages cut updates after a change to about 0.3× of the earlier rule on held-out maps, but against value iteration, prioritized sweeping, RTDP and LRTDP on the same model the network needed three to four orders of magnitude more counted operations. Technical report: https://doi.org/10.5281/zenodo.25604251

**TADORI: checking a small language model's answers from the outside (E2–E20)**: https://github.com/mst-design2020/akane-e2-experiments
- Dictionary definitions, rules, retrieved sentences and a small NLI model check the answers, with the model itself doing only narrow jobs such as picking word senses.

Links
- DOI of the TADORI experiments (all versions): https://doi.org/10.5281/zenodo.24045799
- DOI of the p-bit technical report (all versions): https://doi.org/10.5281/zenodo.25604251
- ORCID: https://orcid.org/0009-0001-6803-654X
- Research page (Japanese): https://mst-design.jp/research/
- Articles (Japanese): https://note.com/mst_design2020 · https://zenn.dev/mst_design2020

Questions and comments are welcome in the [Discussions](https://github.com/mst-design2020/akane-e2-experiments/discussions) of the TADORI repository, or in the Issues of either repository.

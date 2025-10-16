---
title: "Opponent Shaping in LLM Agents"
collection: publications
category: manuscripts
permalink: /publication/2025-10-09-ShapeLLM
excerpt: "This paper extends opponent shaping to LLM-based agents. We investigate whether LLMs can influence co-players' learning dynamics in game-theoretic settings, steering them toward exploitable outcomes in competitive games or improved cooperation in cooperative ones."
date: 2025-10-09
venue: 'arXiv Preprint'
slidesurl: #'http://academicpages.github.io/files/slides1.pdf'
paperurl: 'https://arxiv.org/abs/2510.08255'
bibtexurl: #'http://academicpages.github.io/files/bibtex1.bib'
citation: 'Emili Garcia Segura, M., Hailes, S., Musolesi, M. (2025). &quot;Opponent Shaping in LLM Agents.&quot; <i>arXiv 2510.08255</i>.'
---
Large Language Models (LLMs) are increasingly being deployed as autonomous agents in real-world environments. As these deployments scale, multi-agent interactions become inevitable, making it essential to understand strategic behavior in such systems. A central open question is whether LLM agents, like reinforcement learning agents, can shape the learning dynamics and influence the behavior of others through interaction alone. In this paper, we present the first investigation of opponent shaping (OS) with LLM-based agents. Existing OS algorithms cannot be directly applied to LLMs, as they require higher-order derivatives, face scalability constraints, or depend on architectural components that are absent in transformers. To address this gap, we introduce ShapeLLM, an adaptation of model-free OS methods tailored for transformer-based agents. Using ShapeLLM, we examine whether LLM agents can influence co-players' learning dynamics across diverse game-theoretic environments. We demonstrate that LLM agents can successfully guide opponents toward exploitable equilibria in competitive games (Iterated Prisoner's Dilemma, Matching Pennies, and Chicken) and promote coordination and improve collective welfare in cooperative games (Iterated Stag Hunt and a cooperative version of the Prisoner's Dilemma). Our findings show that LLM agents can both shape and be shaped through interaction, establishing opponent shaping as a key dimension of multi-agent LLM research.
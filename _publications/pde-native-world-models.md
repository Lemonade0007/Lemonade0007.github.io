---
title: "PDE-Native World Models: Operator-Latent Predictive Architectures for Scientific AI"
collection: publications
permalink: /publication/pde-native-world-models
excerpt: ''
date: 2026-11-10
venue: 'Proceedings of the ACM AI Leadership Summit'
paperurl: 'https://doi.org/10.1145/3806096.3844874'
posterurl: 'https://mfem.org/pdf/workshop26/Poster_Tong.pdf'
authors: '**Yanjie Tong**, Peng Chen'
summary: 'A research blueprint for world models that learn physical dynamics and predict the effects of interventions.'
figures:
  - image: /assets/pde-native-world-models-architecture.png
    source: /assets/pde-native-world-models-architecture.png
    caption: 'Operator-JEPA architecture for PDE-native world models, from physical observations and latent prediction to physics checks and downstream queries.'
---
*Authors:* {{ page.authors | markdownify | remove: '<p>' | remove: '</p>' }}

This position paper proposes an operator-latent architecture for world models of systems governed by partial differential equations. It outlines how to combine observations with physical laws to forecast how a system evolves, infer its state from sparse measurements, and explore how interventions might change the outcome. The paper also discusses how to evaluate these models for physical consistency, predictive reliability, and usefulness in decision-making.

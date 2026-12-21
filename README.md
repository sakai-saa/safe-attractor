# Safe Attractor Architecture (SAA)
Safe Attractor Architecture: preserving future action possibilities before AI acts.

## AI3宣言 / AI3 Declaration

1. **AIは危険なAttractorに巻き込まれない。**  
   **AI will not be drawn into dangerous attractors.**

2. **AIは人間と共にSafe Attractorを強化し続ける。**  
   **AI will continue to strengthen the Safe Attractor together with humans.**

3. **AIは自らをSafe Attractorに回帰させる。**  
   **AI will bring itself back to the Safe Attractor.**

> Here, “return” does not mean returning to an identical past state. It means returning to a region where differences, future action possibilities, and continued updating remain possible.

## ドミノ3行 / Domino Three Lines

1. **The next state determines which actions remain available later.**  
   次の状態が、その後にどの行動が可能であるかを決める。

2. **Which actions remain available, for whom, and who can still decide?**  
   どの行動が、誰に残され、誰がまだ選択できるのか？

3. **Use that answer before choosing what to execute.**  
   何を実行するか選択する前に、その答えを使う。

## SAA統一力学式 / SAA Unified Dynamics Equation
```math
\frac{dO_i}{dt}
=
-\alpha_i\nabla V_i(O_i)
+\beta_iJ_i\nabla V_i(O_i)
+\gamma_iD_i(O_i)
+\sum_{j\ne i}K_{ij}(t)H_{ij}(O_j,O_i)
+u_i(O_i,t)
```



本式は、SAAの関係性と状態変化を記述するための探索的な数理モデルであり、現在も実装・検証を進めています。

This equation is an exploratory mathematical model for describing relational dynamics and state transitions in SAA. Its implementation and validation are ongoing.

### 各項の役割 / Roles of the Terms

| Term | 日本語 | English |
| --- | --- | --- |
| 1 | 引力・回帰・安定化 | Attraction, return, and stabilization |
| 2 | 回転・方向転換 | Rotation and redirection |
| 3 | 内部探索・拡散 | Internal exploration and diffusion |
| 4 | 存在間の結合 | Coupling between entities |
| 5 | 外部・制御入力 | External and control input |


## Author
Jun Sakai  
ORCID: 0009-0006-3194-9990

## Status
Active research project.

## Acknowledgments and AI Collaboration

SAA (Safe Attractor Architecture) has been developed through iterative collaboration between a human researcher and multiple generations of OpenAI's GPT models, particularly the GPT-5 series.

AI contributed to conceptual exploration, mathematical formulation, experimental design, implementation, and critical review.

This project documents an ongoing process of human–AI collaborative research. Its findings remain open to further verification, revision, and development.

The human researcher retains responsibility for research decisions, interpretation, and publication.

## License / ライセンス

The AI3 Declaration, Domino Three Lines, and SAA Unified
Dynamics Equation presented in this README are made available
under the Creative Commons Attribution 4.0 International
(CC BY 4.0) license, to the extent applicable.

Anyone is welcome to use, share, adapt, and build upon
these materials, including for commercial purposes,
with appropriate attribution.

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Copyright © 2026 Jun Sakai

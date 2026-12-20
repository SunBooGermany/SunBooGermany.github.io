---
layout: post
title: "Why does AtomMOF predict the final structure at each step?"
title_ko: "AtomMOF는 왜 매 단계에서 최종 구조를 예측할까?"
date: 2026-12-20
category: llm-probabilistic-approaches
category_label: "LLM & Probabilistic Approaches"
research_group: algorithmic_reviews
research_category: llm-probabilistic-approaches
research_category_label: "LLM & Probabilistic Approaches"
application_category: ""
application_category_label: ""
method_category: "llm-probabilistic-approaches"
method_category_label: "LLM & Probabilistic Approaches"
paper_title: "AtomMOF: All-Atom Flow Matching for MOF-Adsorbate Structure Prediction"
authors: "Nayoung Kim, Honghui Kim, Sihyun Yu, Minkyu Kim, Seongsu Kim, Sungsoo Ahn"
venue: "NeurIPS"
year: "2026"
doi: "10.48550/arXiv.2602.07351"
arxiv: "2602.07351"
source_url: "https://arxiv.org/pdf/2602.07351"
tags:
  - "AtomMOF"
  - "metal-organic frameworks"
  - "variational flow matching"
  - "Feynman-Kac steering"
  - "adsorption"
  - "direct air capture"
excerpt: "AtomMOF uses its prediction of the final structure to decide how to move each atom. The same prediction helps it select which candidates to keep during generation."
excerpt_ko: "AtomMOF는 최종 구조를 예측해 각 원자를 어디로 옮길지 정한다. 생성 도중에 어떤 후보를 남길지 고를 때도 같은 예측값을 쓴다."
language: "en-ko"
has_korean_note: false
---

Calculating where CO₂ will bind inside a metal-organic framework (MOF) usually requires the 3D structure of the framework. [Kim and colleagues](https://arxiv.org/abs/2602.07351) represent the metal nodes, organic linkers and adsorbates as molecular graphs and **predict the atomic coordinates of the framework and its adsorbates together.**

## What can we do with distances within a molecule?

MOFFlow rotates and translates an entire organic linker as one rigid body. This saves us from placing each atom separately, but no rotation changes the distance between two atoms in the same linker. If interactions with a metal change a bond length, the model cannot capture that change.

In AtomMOF, atoms within a linker can move independently. The authors compute pairwise distances and displacements from the linker’s reference coordinates. The network combines them with bond types to learn a [bias for each attention score](https://arxiv.org/pdf/2602.07351#page=4). The reference distance helps determine how much information from one atom enters the prediction for another. Their actual separation can change during generation.

## Moving atoms toward a predicted structure

Let <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>z</mi></mrow></math> collect the atomic coordinates and lattice parameters. To train AtomMOF with [variational flow matching](https://arxiv.org/pdf/2602.07351#page=3), the authors draw a straight line from a random initial state <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>0</mn></msub></mrow></math> to a crystal structure <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>1</mn></msub></mrow></math> in the data. At a fraction <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>t</mi></mrow></math> of the way along the line, the velocity is the displacement to the endpoint divided by the time remaining.

<div style="overflow-x:auto;margin:1.1em 0">
<div style="min-width:max-content;padding:0.35em 0.25em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>z</mi><mi>t</mi></msub><mo>=</mo><mo stretchy="false">(</mo><mn>1</mn><mo>−</mo><mi>t</mi><mo stretchy="false">)</mo><msub><mi>z</mi><mn>0</mn></msub><mo>+</mo><mi>t</mi><msub><mi>z</mi><mn>1</mn></msub></mrow></math></div>
<div style="min-width:max-content;padding:0.35em 0.25em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mi>d</mi><msub><mi>z</mi><mi>t</mi></msub></mrow><mrow><mi>d</mi><mi>t</mi></mrow></mfrac><mo>=</mo><msub><mi>z</mi><mn>1</mn></msub><mo>−</mo><msub><mi>z</mi><mn>0</mn></msub><mo>=</mo><mfrac><mrow><msub><mi>z</mi><mn>1</mn></msub><mo>−</mo><msub><mi>z</mi><mi>t</mi></msub></mrow><mrow><mn>1</mn><mo>−</mo><mi>t</mi></mrow></mfrac><mo>,</mo><mspace width="1em" /><mi>t</mi><mo>&lt;</mo><mn>1</mn></mrow></math></div>
</div>

Given the intermediate state <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mi>t</mi></msub></mrow></math>, AtomMOF learns to predict the final structure <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>1</mn></msub></mrow></math> by minimizing absolute errors in the coordinates and lattice parameters. At inference time, we replace <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>1</mn></msub></mrow></math> in the velocity formula with the prediction <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mover accent="true"><mi>z</mi><mo>^</mo></mover><mn>1</mn></msub></mrow></math> and take one step. The network revises its endpoint prediction at the new position, so the path can curve.

## Using the same prediction to select candidates

What interested me most was the Feynman-Kac (FK) steering step. Partway through generation, the atoms can still be so disordered that the energy of the current structure tells us little about which candidates to keep. The authors **evaluate the energy of the final structure they just predicted to compute the velocity.**

[Algorithm 7](https://arxiv.org/pdf/2602.07351#page=18) assigns larger weights to lower-energy candidates and draws <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>K</mi></mrow></math> times with replacement from the <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>K</mi></mrow></math> candidates. If we pick a candidate several times and solve the same deterministic differential equation from the same state, all the copies follow the same path. The authors add independent noise to each copy when updating the coordinates so that the copies can explore different structures.

The default rule in [Table 5](https://arxiv.org/pdf/2602.07351#page=18), Immediate, uses the energy predicted at resampling step <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>i</mi></mrow></math>, denoted by <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>E</mi><mi>i</mi></msub></mrow></math>, to assign each candidate a weight of <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>−</mo><mi>λ</mi><msub><mi>E</mi><mi>i</mi></msub></mrow></msup></mrow></math>. Increasing <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>λ</mi></mrow></math> favors lower energies more strongly. Multiplying the weights along one path gives

<div style="overflow-x:auto;margin:1.1em 0">
<div style="min-width:max-content;padding:0.35em 0.25em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>∏</mo><mi>i</mi></munder><msup><mi>e</mi><mrow><mo>−</mo><mi>λ</mi><msub><mi>E</mi><mi>i</mi></msub></mrow></msup><mo>=</mo><mi>exp</mi><mrow><mo stretchy="true" fence="true" form="prefix">(</mo><mo>−</mo><mi>λ</mi><msub><mo>∑</mo><mi>i</mi></msub><msub><mi>E</mi><mi>i</mi></msub><mo stretchy="true" fence="true" form="postfix">)</mo></mrow></mrow></math></div>
</div>

Suppose A and B start out equally likely. The predicted relative energy of A falls from 2 to 0 while that of B rises from 0 to 1. The final scores alone favor A. Multiplying the two weights gives <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>−</mo><mn>2</mn><mi>λ</mi></mrow></msup></mrow></math> for A and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>−</mo><mi>λ</mi></mrow></msup></mrow></math> for B, so B has the advantage for <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>λ</mi><mo>&gt;</mo><mn>0</mn></mrow></math>.

We can change the selection criterion without retraining the generator. Resampling uses only function values, so the score need not be differentiable. In the [BW experiment](https://arxiv.org/pdf/2602.07351#page=7), the authors selected frameworks by the energy predicted by a machine-learned interatomic potential. In the [ODAC25 adsorption energy experiment](https://arxiv.org/pdf/2602.07351#page=9), they needed starting structures for energy minimization. They penalized atomic overlap during generation and minimized the energy only after generating the structures.

## Reference

Kim, N., Kim, H., Yu, S., Kim, M., Kim, S., & Ahn, S. (2026). *AtomMOF: All-Atom Flow Matching for MOF-Adsorbate Structure Prediction*. NeurIPS 2026. [arXiv:2602.07351v3](https://arxiv.org/abs/2602.07351) · [DOI](https://doi.org/10.48550/arXiv.2602.07351) · [Code](https://github.com/nayoung10/AtomMOF)

<!-- ko -->

금속 유기 골격체(MOF) 안에서 CO₂가 어디에 흡착될지 계산하려면 보통 골격의 3차원 구조가 필요하다. [Kim 등](https://arxiv.org/abs/2602.07351)은 금속 노드, 유기 연결체, 흡착 분자를 각각 그래프로 표현한 뒤 **골격과 흡착 분자의 원자 좌표를 함께 예측한다.**

## 분자 내부의 거리를 어디에 쓸까?

MOFFlow는 유기 연결체 하나를 통째로 회전시키고 평행이동한다. 원자마다 좌표를 정할 필요가 없지만 같은 연결체 안의 두 원자 사이 거리는 아무리 돌려도 그대로다. 따라서 금속과의 상호작용으로 결합 길이가 달라지는 현상은 표현하기 어렵다.

AtomMOF에서는 연결체 안의 원자도 자유롭게 움직인다. 저자들은 연결체의 참고 좌표에서 원자 쌍마다 거리와 상대 위치를 구하고, 결합 종류와 함께 신경망에 넣어 [attention 점수에 더할 값](https://arxiv.org/pdf/2602.07351#page=4)을 학습한다. 한 원자의 위치를 예측할 때 다른 원자의 정보를 얼마나 반영할지 정하는 데 둘 사이의 거리를 쓴다. 두 원자 사이의 실제 거리는 생성 과정에서 달라질 수 있다.

## 최종 구조를 예측해 원자를 옮긴다

원자 좌표와 격자 변수를 묶어 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>z</mi></mrow></math>로 쓰자. AtomMOF의 [variational flow matching](https://arxiv.org/pdf/2602.07351#page=3)에서는 학습할 때 무작위로 뽑은 초기 상태 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>0</mn></msub></mrow></math>와 데이터에 있는 결정 구조 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>1</mn></msub></mrow></math>을 직선으로 잇는다. 생성 진행률을 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>t</mi></mrow></math>라 하면 이 직선을 따라가는 속도는 현재 위치에서 끝점까지의 변위를 남은 시간으로 나눈 값이다.

<div style="overflow-x:auto;margin:1.1em 0">
<div style="min-width:max-content;padding:0.35em 0.25em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>z</mi><mi>t</mi></msub><mo>=</mo><mo stretchy="false">(</mo><mn>1</mn><mo>−</mo><mi>t</mi><mo stretchy="false">)</mo><msub><mi>z</mi><mn>0</mn></msub><mo>+</mo><mi>t</mi><msub><mi>z</mi><mn>1</mn></msub></mrow></math></div>
<div style="min-width:max-content;padding:0.35em 0.25em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mi>d</mi><msub><mi>z</mi><mi>t</mi></msub></mrow><mrow><mi>d</mi><mi>t</mi></mrow></mfrac><mo>=</mo><msub><mi>z</mi><mn>1</mn></msub><mo>−</mo><msub><mi>z</mi><mn>0</mn></msub><mo>=</mo><mfrac><mrow><msub><mi>z</mi><mn>1</mn></msub><mo>−</mo><msub><mi>z</mi><mi>t</mi></msub></mrow><mrow><mn>1</mn><mo>−</mo><mi>t</mi></mrow></mfrac><mo>,</mo><mspace width="1em" /><mi>t</mi><mo>&lt;</mo><mn>1</mn></mrow></math></div>
</div>

AtomMOF는 중간 상태 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mi>t</mi></msub></mrow></math>를 보고 최종 구조 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>1</mn></msub></mrow></math>을 예측한다. 예측한 좌표와 격자 변수가 실제 값에 가까워지도록 각 변수의 절대오차를 줄인다. 추론할 때는 위 식의 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>z</mi><mn>1</mn></msub></mrow></math>에 예측값 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mover accent="true"><mi>z</mi><mo>^</mo></mover><mn>1</mn></msub></mrow></math>을 넣어 한 걸음 움직인다. 옮긴 자리에서 다시 끝점을 예측하므로 실제 생성 경로는 휠 수 있다.

## 같은 예측값으로 다음 후보를 고른다

내가 이 논문에서 흥미롭게 본 부분은 Feynman-Kac(FK) steering이다. 생성 도중에는 원자들이 뒤섞여 있어 현재 구조의 에너지를 계산해도 어느 후보가 유망한지 알기 어렵다. 저자들은 **이동 방향을 구할 때 예측해 둔 최종 구조의 에너지를 계산한다.**

[알고리즘 7](https://arxiv.org/pdf/2602.07351#page=18)에서는 에너지가 낮은 후보에 더 큰 가중치를 주고 후보 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>K</mi></mrow></math>개 중에서 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>K</mi></mrow></math>개를 복원추출한다. 한 후보가 여러 번 뽑혀도 같은 상태에서 같은 결정론적 미분방정식을 풀면 계속 같은 경로를 따라간다. 그래서 원자 좌표를 갱신할 때 복사본마다 독립적인 잡음을 더해 서로 다른 구조를 탐색하게 한다.

[표 5](https://arxiv.org/pdf/2602.07351#page=18)에서 저자들이 기본으로 쓴 Immediate는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>i</mi></mrow></math>번째 재표집에서 예측한 에너지 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>E</mi><mi>i</mi></msub></mrow></math>에 따라 가중치를 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>−</mo><mi>λ</mi><msub><mi>E</mi><mi>i</mi></msub></mrow></msup></mrow></math>로 정한다. <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>λ</mi></mrow></math>가 클수록 에너지가 낮은 쪽에 더 많은 기회가 간다. 한 경로를 따라 가중치를 곱해 보자.

<div style="overflow-x:auto;margin:1.1em 0">
<div style="min-width:max-content;padding:0.35em 0.25em"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>∏</mo><mi>i</mi></munder><msup><mi>e</mi><mrow><mo>−</mo><mi>λ</mi><msub><mi>E</mi><mi>i</mi></msub></mrow></msup><mo>=</mo><mi>exp</mi><mrow><mo stretchy="true" fence="true" form="prefix">(</mo><mo>−</mo><mi>λ</mi><msub><mo>∑</mo><mi>i</mi></msub><msub><mi>E</mi><mi>i</mi></msub><mo stretchy="true" fence="true" form="postfix">)</mo></mrow></mrow></math></div>
</div>

두 후보 A와 B의 초기 확률은 같고, 예측한 상대 에너지가 A는 2에서 0으로, B는 0에서 1로 바뀌었다고 하자. 마지막 값만 보면 A가 유리하다. 두 번의 가중치를 곱하면 A는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>−</mo><mn>2</mn><mi>λ</mi></mrow></msup></mrow></math>, B는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>−</mo><mi>λ</mi></mrow></msup></mrow></math>이므로 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>λ</mi><mo>&gt;</mo><mn>0</mn></mrow></math>일 때 B가 유리하다.

이렇게 후보를 고르면 생성모델을 다시 학습하지 않고도 평가 기준을 바꿀 수 있다. 재표집에는 함숫값만 필요하므로 미분이 안 되는 함수도 쓸 수 있다. 실제로 저자들은 [BW 실험](https://arxiv.org/pdf/2602.07351#page=7)에서 원자간 퍼텐셜 모델이 예측한 에너지로 골격을 골랐다. 반면 [ODAC25의 흡착 에너지 실험](https://arxiv.org/pdf/2602.07351#page=9)에서는 에너지 최소화에 쓸 초기 구조가 필요했다. 그래서 생성 도중에는 원자들이 겹치는 정도에 벌점을 주고, 완성된 구조에 대해서만 에너지를 최소화했다.

## 참고문헌

Kim, N., Kim, H., Yu, S., Kim, M., Kim, S., & Ahn, S. (2026). *AtomMOF: All-Atom Flow Matching for MOF-Adsorbate Structure Prediction*. NeurIPS 2026. [arXiv:2602.07351v3](https://arxiv.org/abs/2602.07351) · [DOI](https://doi.org/10.48550/arXiv.2602.07351) · [공개 코드](https://github.com/nayoung10/AtomMOF)

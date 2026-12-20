---
layout: post
title: "Why can 1SPSA diverge with an unbiased gradient estimate?"
title_ko: "기울기 추정값의 평균은 정확한데 왜 1SPSA는 발산할까?"
date: 2026-12-14
category: stochastic-nonlinear-optimization
category_label: "Mathematical Optimization"
research_group: algorithmic_reviews
research_category: stochastic-nonlinear-optimization
research_category_label: "Mathematical Optimization"
application_category: ""
application_category_label: ""
method_category: "stochastic-nonlinear-optimization"
method_category_label: "Mathematical Optimization"
paper_title: "Stabilization and Acceleration of Single-Observation Gradient-Free Optimization via State-Dependent Exploration and Zig-Zag Probing"
authors: "Caio Kalil Lauand, Sean Meyn"
venue: "arXiv preprint (extended version of a manuscript submitted to IEEE Transactions on Automatic Control)"
year: "2026"
doi: "10.48550/arXiv.2612.16645"
arxiv: "2612.16645"
source_url: "https://arxiv.org/html/2612.16645v1"
tags:
  - "1SPSA"
  - "gradient-free optimization"
  - "stochastic approximation"
  - "zig-zag probing"
  - "tamed washout filter"
  - "PI controller tuning"
excerpt: "Adding a constant to the cost leaves the gradient unchanged but alters the size of a 1SPSA step. Can we reduce that effect with just one measurement per step?"
excerpt_ko: "비용에 상수를 더해도 기울기는 그대로다. 그런데 1SPSA에서는 그 상수가 한 걸음의 크기를 바꾼다. 비용을 한 번만 측정하고도 이 영향을 줄일 수 있을까?"
language: "en-ko"
has_korean_note: false
---

Comparing the cost of raising a PI controller gain with the cost of lowering it takes two runs of the process. Can we estimate the gradient from the cost of just one run?

Simultaneous perturbation stochastic approximation (SPSA), as described by [Spall (1992)](https://doi.org/10.1109/9.119632), perturbs several variables at once. Its single-observation variant, [1SPSA](https://www.sciencedirect.com/science/article/pii/S0005109896001495), updates all of them from one cost measurement. [Lauand and Meyn](https://arxiv.org/abs/2612.16645) show that 1SPSA can diverge even on a quadratic with exact measurements and an unbiased gradient estimate.

## Adding 100 to the cost

Take <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>=</mo><mi>C</mi><mo>+</mo><msup><mi>θ</mi><mn>2</mn></msup></mrow></math>. Whatever the constant *C*, the minimum is at 0 and the gradient at θ = 1 is 2. With a probe radius *h* of 0.1, the costs on either side are *C* + 1.21 and *C* + 0.81. Two-sided SPSA (2SPSA) divides their difference, 0.4, by the distance between the probes, 0.2, to recover the gradient of 2.

1SPSA flips a fair coin to pick just one point. Set ξ = +1 for the right and ξ = −1 for the left. Multiply the observed cost by that sign and divide by *h* to estimate the gradient. Take a step of size α = 0.1. [Eq. (1)](https://arxiv.org/html/2612.16645v1#S1.E1)

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mover accent="true"><mrow><mi>g</mi></mrow><mo>^</mo></mover><mo>=</mo><mfrac><mrow><mi>ξ</mi></mrow><mrow><mi>h</mi></mrow></mfrac><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo>+</mo><mi>h</mi><mi>ξ</mi><mo stretchy="false">)</mo><mo>,</mo><mspace width="1em" /><msub><mi>θ</mi><mrow><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">x</mi><mi mathvariant="normal">t</mi></mrow></mrow></msub><mo>=</mo><mi>θ</mi><mo>−</mo><mi>α</mi><mover accent="true"><mrow><mi>g</mi></mrow><mo>^</mo></mover></mrow></math></div>
</div>

<figure data-spsa-step style="margin:1.4em 0;padding:clamp(12px,3vw,22px);border:1px solid var(--line);border-radius:8px;background:white;font-size:clamp(13px,3.5vw,15px);font-variant-numeric:tabular-nums">
<figcaption style="display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap">
<strong>Position after one step</strong>
<span style="color:var(--muted)">θ = 1, h = α = 0.1</span>
</figcaption>
<div hidden data-controls>
<label style="display:flex;align-items:center;gap:12px;margin-top:12px">
<span>Constant C</span>
<input type="range" min="0" max="100" step="1" value="100" style="flex:1;min-width:5em;height:28px;margin:0;accent-color:var(--green);cursor:pointer"/>
<b data-c style="min-width:2.4em;text-align:right">100</b>
</label>
<label style="display:flex;align-items:center;gap:8px;cursor:pointer;padding:.35em 0">
<input type="checkbox" style="width:17px;height:17px;accent-color:var(--green);margin:0"/>
<span>Subtract the two costs’ mean of <b data-mean>101.01</b></span>
</label>
</div>
<table style="width:100%;border-collapse:collapse;text-align:right;margin-top:.75em" aria-live="polite" aria-atomic="true">
<thead style="color:var(--muted)">
<tr><th scope="col" style="text-align:left;padding:.4em 0">Probe</th><th scope="col">Cost</th><th scope="col">Est. gradient</th><th scope="col">Next θ</th></tr>
</thead>
<tbody>
<tr style="border-top:1px solid var(--line)">
<th scope="row" style="padding:.5em 0;text-align:left;font-weight:500">1.1</th>
<td>101.21</td><td>1,012.1</td><td style="font-weight:700;color:var(--blue)">−100.21</td>
</tr>
<tr style="border-top:1px solid var(--line)">
<th scope="row" style="padding:.5em 0;text-align:left;font-weight:500">0.9</th>
<td>100.81</td><td>−1,008.1</td><td style="font-weight:700;color:var(--green)">101.81</td>
</tr>
</tbody>
<tfoot>
<tr style="border-top:1px solid var(--line)">
<th scope="row" style="padding:.5em 0;text-align:left;font-weight:500">Mean</th>
<td>101.01</td><td>2.0</td><td style="font-weight:700;color:var(--ink)">0.80</td>
</tr>
</tfoot>
</table>
</figure>

Adding 100 to the cost adds ±1,000 to the estimate. The two estimates, 1,012.1 and −1,008.1, still average to 2. The only possible next positions are −100.21 and 101.81. Their mean is 0.8, yet either draw lands us more than 100 units from the minimum.

## Why widen the probe radius far from the minimum?

Can the iterates still diverge if we remove the constant? Set *C* = 0, expand the estimate and substitute *h* = α = 0.1 into the update.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mover accent="true"><mrow><mi>g</mi></mrow><mo>^</mo></mover><mo>=</mo><mn>2</mn><mi>θ</mi><mo>+</mo><mi>ξ</mi><mrow><mo stretchy="true" fence="true" form="prefix">(</mo><mfrac><mrow><msup><mi>θ</mi><mn>2</mn></msup></mrow><mrow><mi>h</mi></mrow></mfrac><mo>+</mo><mi>h</mi><mo stretchy="true" fence="true" form="postfix">)</mo></mrow></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>θ</mi><mrow><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">x</mi><mi mathvariant="normal">t</mi></mrow></mrow></msub><mo>=</mo><mn>0.8</mn><mi>θ</mi><mo>−</mo><mi>ξ</mi><mo stretchy="false">(</mo><msup><mi>θ</mi><mn>2</mn></msup><mo>+</mo><mn>0.01</mn><mo stretchy="false">)</mo></mrow></math></div>
</div>

Starting at 1, two consecutive probes to the left take us to 1.81 and then 4.7341. Even a probe to the right comes too late. Once <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math> reaches 3, the random term has magnitude at least <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>3</mn><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>. Subtracting <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>0.8</mn><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math> still leaves more than <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>2</mn><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>. The distance from zero at least doubles at every step, whichever sign we draw. [Proposition 1](https://arxiv.org/html/2612.16645v1#Thmproposition1)

The authors [increase the probe radius](https://arxiv.org/html/2612.16645v1#S1.E3) as the iterate moves farther from zero. The same *h* that multiplies the direction when we probe divides the cost when we estimate the gradient.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>h</mi><mo>=</mo><mi>ε</mi><mi>b</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>,</mo><mspace width="2em" /><mi>b</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>=</mo><msqrt><mrow><mn>1</mn><mo>+</mo><msup><mi>θ</mi><mn>2</mn></msup></mrow></msqrt></mrow></math></div>
</div>

For large <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>, <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>θ</mi><mn>2</mn></msup><mo>/</mo><mi>h</mi></mrow></math> is roughly <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo><mo>/</mo><mi>ε</mi></mrow></math>. The random term now grows in proportion to <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>, just as the gradient does. At θ = 100, switching from a fixed radius of 0.1 to this rule with ε = 0.1 cuts <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>θ</mi><mn>2</mn></msup><mo>/</mo><mi>h</mi></mrow></math> from 100,000 to about 1,000.

## What cancels in zig-zag probing?

With *C* = 100 the cost is 100 even at the minimum. The gradient there is zero, but with *h* = 0.1 the estimate is ±1,000.1. Can we cancel the large common term as we did with two measurements while taking just one per step?

[Zig-zag probing](https://arxiv.org/html/2612.16645v1#S2.E18) uses each draw from an independent, identically distributed sequence twice. Add it now and subtract it on the next step.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>ξ</mi><mi>n</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>W</mi><mi>n</mi></msub><mo>−</mo><msub><mi>W</mi><mrow><mi>n</mi><mo>−</mo><mn>1</mn></mrow></msub></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mo>,</mo><mspace width="1em" /><munderover><mo>∑</mo><mrow><mi>n</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><msub><mi>ξ</mi><mi>n</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>W</mi><mi>N</mi></msub><mo>−</mo><msub><mi>W</mi><mn>0</mn></msub></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>
</div>

Substitute this direction into the quadratic example. If we hold θ fixed and sum the estimates, all the intermediate draws cancel in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>ξ</mi><mi>n</mi></msub><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>/</mo><mi>h</mi></mrow></math>. The gradient <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>2</mn><mi>θ</mi></mrow></math> gets multiplied by <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msubsup><mi>ξ</mi><mi>n</mi><mn>2</mn></msubsup></mrow></math>. For draws with zero mean and unit variance, this square has expectation 1, so the gradient survives averaging.

In practice, we use <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>W</mi><mi>n</mi></msub></mrow></math> to update θ. By the time we subtract that same draw, its coefficient <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>/</mo><mi>h</mi></mrow></math> has changed. If the change in the coefficient is correlated with <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>W</mi><mi>n</mi></msub></mrow></math>, their product has a nonzero mean. Zig-zag probing can therefore reduce variance while [introducing bias](https://arxiv.org/html/2612.16645v1#S3.SS4).

## How much should we subtract from the observed cost?

Suppose we knew in advance that the two costs in the opening example, 101.21 and 100.81, average to 101.01. Subtracting 101.01 from the one we observe leaves either +0.2 or −0.2. Multiply by the sign of the probe and divide by 0.1. Either way we get 2.

Could we use a running average of past costs instead? If we draw the next direction independently of the past, the running average is already fixed when we multiply it by +1 or −1 with equal probability. That term has zero mean. Even an imperfect baseline preserves the mean gradient estimate. [Lemma IV.1](https://arxiv.org/html/2612.16645v1#S4.Thmlemma1)

If the cost drops from 10,000 to 1, the average can stay in the thousands for a while. Subtracting it makes the step larger. The [tamed washout filter](https://arxiv.org/html/2612.16645v1#S4.E62) **first divides the cost by <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>b</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo></mrow></math> and then subtracts the running average of these normalized costs.** The filter input now grows linearly in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>. Multiplying the residual by <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ξ</mi><mo>/</mo><mi>ε</mi></mrow></math> gives the gradient estimate. The same residual updates the running average.

In their [PI controller experiment](https://arxiv.org/html/2612.16645v1#S5.SS2), the authors drew independent probes and varied the radius with the controller gains (ε = 0.2). They averaged the proportional gain over the last two thirds of each 100,000-step run. Across 20 runs, the filter reduced the standard deviation of these averages from 0.131 to 0.0025.

What is the mean error of −0.0003 in [Table III](https://arxiv.org/html/2612.16645v1#S5.T3) measured against? The reference is the gain at which the mean update vanishes. Solving for that root again with the same model gives a proportional gain of 2.25105. Minimizing the cost directly gives 2.21763. Measured against the optimum, the mean error changes sign to 2.25105 − 2.21763 − 0.0003 ≈ **+0.0331**.

<!-- ko -->

PI 제어기의 이득을 조금 올렸을 때와 내렸을 때의 비용을 비교하려면 공정을 두 번 운전해야 한다. 한 번만 운전해서 얻은 비용으로도 기울기를 추정할 수 있을까?

[Spall(1992)](https://doi.org/10.1109/9.119632)의 동시 섭동 확률 근사법(SPSA)은 여러 변수를 한꺼번에 조금씩 바꾼다. 그중 [1SPSA](https://www.sciencedirect.com/science/article/pii/S0005109896001495)는 한 번 측정한 비용으로 모든 변수를 갱신한다. [Lauand와 Meyn](https://arxiv.org/abs/2612.16645)은 측정 오차가 없고 기울기 추정값의 평균도 정확한 이차함수에서조차 1SPSA가 발산할 수 있음을 보였다.

## 비용에 100을 더하면

비용이 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>=</mo><mi>C</mi><mo>+</mo><msup><mi>θ</mi><mn>2</mn></msup></mrow></math>이라고 하자. 상수 *C*를 어떻게 정하든 최적점은 0이고 θ = 1에서 기울기는 2다. 탐색 폭 *h*를 0.1로 잡으면 양쪽의 비용은 *C* + 1.21과 *C* + 0.81이다. 2SPSA는 두 값의 차이 0.4를 두 점 사이의 거리 0.2로 나눠 기울기 2를 얻는다.

1SPSA는 매번 동전을 던져 두 점 중 한 곳만 고른다. 오른쪽이면 ξ = +1, 왼쪽이면 ξ = −1이다. 관측한 비용에 부호를 붙이고 *h*로 나눈 값으로 θ를 갱신한다. 학습률 α는 0.1로 두자. [논문 식 (1)](https://arxiv.org/html/2612.16645v1#S1.E1)

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mover accent="true"><mrow><mi>g</mi></mrow><mo>^</mo></mover><mo>=</mo><mfrac><mrow><mi>ξ</mi></mrow><mrow><mi>h</mi></mrow></mfrac><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo>+</mo><mi>h</mi><mi>ξ</mi><mo stretchy="false">)</mo><mo>,</mo><mspace width="1em" /><msub><mi>θ</mi><mrow><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">x</mi><mi mathvariant="normal">t</mi></mrow></mrow></msub><mo>=</mo><mi>θ</mi><mo>−</mo><mi>α</mi><mover accent="true"><mrow><mi>g</mi></mrow><mo>^</mo></mover></mrow></math></div>
</div>

<figure data-spsa-step style="margin:1.4em 0;padding:clamp(12px,3vw,22px);border:1px solid var(--line);border-radius:8px;background:white;font-size:clamp(13px,3.5vw,15px);font-variant-numeric:tabular-nums">
<figcaption style="display:flex;align-items:center;justify-content:space-between;gap:8px;flex-wrap:wrap">
<strong>한 번 갱신한 뒤의 위치</strong>
<span style="color:var(--muted)">θ = 1, h = α = 0.1</span>
</figcaption>
<div hidden data-controls>
<label style="display:flex;align-items:center;gap:12px;margin-top:12px">
<span>상수 C</span>
<input type="range" min="0" max="100" step="1" value="100" style="flex:1;min-width:5em;height:28px;margin:0;accent-color:var(--green);cursor:pointer"/>
<b data-c style="min-width:2.4em;text-align:right">100</b>
</label>
<label style="display:flex;align-items:center;gap:8px;cursor:pointer;padding:.35em 0">
<input type="checkbox" style="width:17px;height:17px;accent-color:var(--green);margin:0"/>
<span>두 비용의 평균 <b data-mean>101.01</b>을 미리 빼기</span>
</label>
</div>
<table style="width:100%;border-collapse:collapse;text-align:right;margin-top:.75em" aria-live="polite" aria-atomic="true">
<thead style="color:var(--muted)">
<tr><th scope="col" style="text-align:left;padding:.4em 0">탐색점</th><th scope="col">비용</th><th scope="col">기울기 추정값</th><th scope="col">다음 θ</th></tr>
</thead>
<tbody>
<tr style="border-top:1px solid var(--line)">
<th scope="row" style="padding:.5em 0;text-align:left;font-weight:500">1.1</th>
<td>101.21</td><td>1,012.1</td><td style="font-weight:700;color:var(--blue)">−100.21</td>
</tr>
<tr style="border-top:1px solid var(--line)">
<th scope="row" style="padding:.5em 0;text-align:left;font-weight:500">0.9</th>
<td>100.81</td><td>−1,008.1</td><td style="font-weight:700;color:var(--green)">101.81</td>
</tr>
</tbody>
<tfoot>
<tr style="border-top:1px solid var(--line)">
<th scope="row" style="padding:.5em 0;text-align:left;font-weight:500">평균</th>
<td>101.01</td><td>2.0</td><td style="font-weight:700;color:var(--ink)">0.80</td>
</tr>
</tfoot>
</table>
</figure>

비용에 100을 더하면 추정값에 ±1,000이 더해진다. 두 추정값 1,012.1과 −1,008.1의 평균은 여전히 2다. 다음 위치도 평균을 내면 0.8이지만 실제로 가는 곳은 −100.21 또는 101.81이다. 어느 쪽을 뽑아도 최적점에서 100 넘게 떨어진다.

## 멀리 벗어날수록 탐색 폭을 넓히는 이유

상수를 빼도 발산할까? *C* = 0으로 놓고 기울기 추정식을 전개한 뒤 *h* = α = 0.1을 대입해 보자.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mover accent="true"><mrow><mi>g</mi></mrow><mo>^</mo></mover><mo>=</mo><mn>2</mn><mi>θ</mi><mo>+</mo><mi>ξ</mi><mrow><mo stretchy="true" fence="true" form="prefix">(</mo><mfrac><mrow><msup><mi>θ</mi><mn>2</mn></msup></mrow><mrow><mi>h</mi></mrow></mfrac><mo>+</mo><mi>h</mi><mo stretchy="true" fence="true" form="postfix">)</mo></mrow></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>θ</mi><mrow><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">x</mi><mi mathvariant="normal">t</mi></mrow></mrow></msub><mo>=</mo><mn>0.8</mn><mi>θ</mi><mo>−</mo><mi>ξ</mi><mo stretchy="false">(</mo><msup><mi>θ</mi><mn>2</mn></msup><mo>+</mo><mn>0.01</mn><mo stretchy="false">)</mo></mrow></math></div>
</div>

1에서 출발해 왼쪽을 두 번 연속 뽑으면 1.81을 거쳐 4.7341에 이른다. 이제 오른쪽을 뽑아도 늦었다. <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>가 3 이상이면 무작위 항의 크기가 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>3</mn><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math> 이상이라서 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>0.8</mn><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>를 빼도 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>2</mn><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>보다 크다. 어느 부호를 뽑든 원점까지의 거리가 매번 두 배 이상이 된다. [명제 1](https://arxiv.org/html/2612.16645v1#Thmproposition1)

여기서 저자들은 원점에서 멀어질수록 오히려 [탐색 폭을 넓힌다](https://arxiv.org/html/2612.16645v1#S1.E3). 비용을 측정할 때 곱한 *h*가 기울기를 추정할 때는 분모에 들어간다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>h</mi><mo>=</mo><mi>ε</mi><mi>b</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>,</mo><mspace width="2em" /><mi>b</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>=</mo><msqrt><mrow><mn>1</mn><mo>+</mo><msup><mi>θ</mi><mn>2</mn></msup></mrow></msqrt></mrow></math></div>
</div>

원점에서 멀어져 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>가 커지면 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>θ</mi><mn>2</mn></msup><mo>/</mo><mi>h</mi></mrow></math>는 대략 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo><mo>/</mo><mi>ε</mi></mrow></math>이다. 무작위 항도 이제 기울기처럼 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>에 비례해 커진다. θ = 100에서 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>θ</mi><mn>2</mn></msup><mo>/</mo><mi>h</mi></mrow></math>는 *h*를 0.1로 고정하면 100,000이지만 ε = 0.1로 두고 탐색 폭을 넓히면 약 1,000이다.

## 지그재그 탐색에서 무엇이 상쇄될까?

*C* = 100이면 최적점에서도 비용이 100이다. *h* = 0.1일 때 실제 기울기는 0인데 추정값은 ±1,000.1이다. 매번 한 번씩만 측정하면서 두 번 측정할 때처럼 큰 공통 항을 지울 수 있을까?

[지그재그 탐색](https://arxiv.org/html/2612.16645v1#S2.E18)은 같은 분포에서 독립적으로 뽑은 난수를 각각 두 번씩 쓴다. 이번에 더한 값을 다음에 뺀다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>ξ</mi><mi>n</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>W</mi><mi>n</mi></msub><mo>−</mo><msub><mi>W</mi><mrow><mi>n</mi><mo>−</mo><mn>1</mn></mrow></msub></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mo>,</mo><mspace width="1em" /><munderover><mo>∑</mo><mrow><mi>n</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><msub><mi>ξ</mi><mi>n</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>W</mi><mi>N</mi></msub><mo>−</mo><msub><mi>W</mi><mn>0</mn></msub></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>
</div>

앞의 이차함수에 이 방향을 대입해 보자. θ를 고정하고 추정값을 더하면 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>ξ</mi><mi>n</mi></msub><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>/</mo><mi>h</mi></mrow></math>에서 중간 난수가 모두 지워진다. 기울기 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>2</mn><mi>θ</mi></mrow></math>에 곱해지는 값은 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msubsup><mi>ξ</mi><mi>n</mi><mn>2</mn></msubsup></mrow></math>이다. 난수의 평균이 0이고 분산이 1이면 이 제곱의 기댓값은 1이므로 기울기는 남는다.

실제로는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>W</mi><mi>n</mi></msub></mrow></math>으로 θ를 갱신하므로 다음번에 같은 난수를 뺄 때는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>Γ</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo><mo>/</mo><mi>h</mi></mrow></math>가 달라진다. 이 계수의 변화량과 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>W</mi><mi>n</mi></msub></mrow></math> 사이에 상관이 있으면 둘의 곱은 평균을 내도 사라지지 않는다. 지그재그 탐색으로 분산을 줄이면서도 [편향이 생길 수 있다](https://arxiv.org/html/2612.16645v1#S3.SS4).

## 이번에 측정한 비용에서 얼마를 뺄까?

처음 예에서 두 비용 101.21과 100.81의 평균인 101.01을 미리 안다고 하자. 어느 쪽을 측정하든 101.01을 먼저 빼면 남는 값은 +0.2 또는 −0.2다. 방향의 부호를 곱하고 0.1로 나누면 둘 다 2가 된다.

두 비용을 미리 알 수는 없으니 과거에 측정한 비용의 이동평균을 빼면 어떨까? 이번 방향을 과거와 독립적으로 뽑으면 이미 정해진 이동평균에 +1과 −1을 반반의 확률로 곱하게 된다. 이 항의 평균은 0이므로 기준값이 조금 틀려도 기울기 추정값의 평균은 그대로다. [보조정리 IV.1](https://arxiv.org/html/2612.16645v1#S4.Thmlemma1)

문제는 비용이 10,000에서 1로 떨어져도 과거 평균은 한동안 수천에 머물 수 있다는 점이다. 이때는 평균을 빼면 오히려 더 멀리 간다. [Tamed washout 필터](https://arxiv.org/html/2612.16645v1#S4.E62)는 **비용을 먼저 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>b</mi><mo stretchy="false">(</mo><mi>θ</mi><mo stretchy="false">)</mo></mrow></math>로 나눈 다음 그 값의 이동평균을 뺀다.** 이렇게 하면 필터에 들어가는 값도 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">&#124;</mo><mi>θ</mi><mo stretchy="false">&#124;</mo></mrow></math>에 비례해 커진다. 남은 차이에 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ξ</mi><mo>/</mo><mi>ε</mi></mrow></math>을 곱해 기울기를 추정하고 같은 차이로 이동평균도 갱신한다.

[PI 제어기 실험](https://arxiv.org/html/2612.16645v1#S5.SS2)에서 저자들은 이득에 따라 탐색 폭을 조절하고(ε = 0.2) 방향은 독립적으로 뽑았다. 매 실험에서 10만 번 갱신한 뒤 마지막 3분의 2 구간의 비례 이득을 평균했다. 필터를 쓰자 20회 실험에서 구한 이 평균의 표준편차가 0.131에서 0.0025로 줄었다.

그런데 [논문 표 III](https://arxiv.org/html/2612.16645v1#S5.T3)의 평균 오차 −0.0003은 어디서부터 잰 값일까? 기준은 평균 갱신량이 0이 되는 이득이다. 같은 모델에서 평균 갱신식의 근을 다시 구하면 비례 이득은 2.25105다. 비용을 직접 최소화하면 2.21763이 나온다. 최적 이득을 기준으로 하면 평균 오차는 2.25105 − 2.21763 − 0.0003 ≈ **+0.0331**로 부호까지 바뀐다.

<script>
(() => {
  const figures = document.querySelectorAll('[data-spsa-step]');
  const format = (value, digits) => value.toLocaleString('en-US', {
    minimumFractionDigits: digits, maximumFractionDigits: digits
  }).replace('-', '−');

  function update(c, centered) {
    const mean = c + 1.01;
    for (const figure of figures) {
      figure.querySelector('[type=range]').value = c;
      figure.querySelector('[type=checkbox]').checked = centered;
      figure.querySelector('[data-c]').textContent = c;
      figure.querySelector('[data-mean]').textContent = format(mean, 2);
      figure.querySelector('tfoot td').textContent = format(mean, 2);
      const rows = figure.querySelectorAll('tbody tr');
      for (const [i, sign] of [1, -1].entries()) {
        const cost = c + (1 + sign * 0.1) ** 2;
        const gradient = sign * (cost - (centered ? mean : 0)) / 0.1;
        const cells = rows[i].cells;
        cells[1].textContent = format(cost, 2);
        cells[2].textContent = format(gradient, 1);
        cells[3].textContent = format(1 - 0.1 * gradient, 2);
      }
    }
  }

  for (const figure of figures) {
    figure.addEventListener('input', () => update(
      figure.querySelector('[type=range]').valueAsNumber,
      figure.querySelector('[type=checkbox]').checked
    ));
    figure.querySelector('[data-controls]').hidden = false;
  }
  update(100, false);
})();
</script>

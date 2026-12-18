---
layout: post
title: "Physics-Informed Neural Operators as Surrogates for Optimal Control"
title_ko: "최적제어를 위한 서로게이트 모델로서의 Physics-Informed Neural Operators"
date: 2026-12-18
category: stochastic-nonlinear-optimization
category_label: "Mathematical Optimization"
research_group: algorithmic_reviews
research_category: stochastic-nonlinear-optimization
research_category_label: "Mathematical Optimization"
application_category: ""
application_category_label: ""
method_category: "stochastic-nonlinear-optimization"
method_category_label: "Mathematical Optimization"
paper_title: "Physics-Informed Neural Operators as Surrogates for Optimal Control: Residual-Based Error Bounds and Adjoint-Corrected Gradients"
authors: "Oliver Lundqvist, Nuutti Hyvönen, Fabricio Oliveira"
venue: "arXiv preprint"
year: "2026"
doi: ""
arxiv: "2612.26388"
source_url: "https://arxiv.org/html/2612.26388v1"
tags:
  - "optimal control"
  - "physics-informed neural operators"
  - "adjoint methods"
  - "residual-based error bounds"
  - "surrogate optimization"
excerpt: "Adjoint-Corrected Gradients use a single linear adjoint solve at the state predicted by the neural operator. We examine why this correction removes the residual sensitivity term from the gradient error bound."
excerpt_ko: "신경 연산자가 예측한 상태에서 선형 수반방정식을 한 번 풀어 기울기를 보정하는 Adjoint-Corrected Gradients를 다룬다. 이 방법이 기울기 오차 상한에서 잔차 민감도 항을 제거하는 원리를 살펴본다."
language: "en-ko"
has_korean_note: false
---

Suppose the cost would fall if we reduced the control input slightly, but differentiating a neural network tells us to increase it. Can that happen at an operating point where the network predicts the state exactly and the physics residual is zero?

## A slope with the wrong sign at zero residual

Consider choosing a control <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>u</mi></mrow></math> to steer the process state <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>y</mi></mrow></math> so as to minimize the cost <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi></mrow></math>.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mo>min</mo><mrow><mi>u</mi><mo>,</mo><mi>y</mi></mrow></msub><mtext> </mtext><mi>J</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mspace width="1em" /><mtext>s.t.</mtext><mspace width="1em" /><mi>F</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mn>0</mn></mrow></math></div>
</div>

Write <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math> for the state obtained by solving the process equations at each control. If a nonlinear solve at every step is expensive, we can use a trained neural operator to predict <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>y</mi><mi>θ</mi></msub><mo>=</mo><msub><mi>G</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math>. Optimization also requires knowing how much the state changes when we perturb the control.

For a scalar example on <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>0</mn><mo>≤</mo><mi>u</mi><mo>≤</mo><mn>1</mn></mrow></math>, take <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>F</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>y</mi><mo>−</mo><mi>u</mi></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>y</mi></mrow></math>. Add a small sinusoid to the exact state to construct a surrogate, then differentiate both functions.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>u</mi><mo>,</mo><mspace width="1em" /><msub><mi>G</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>u</mi><mo>+</mo><mi>ε</mi><mspace width="0.167em" /><mi>sin</mi><mo stretchy="false">(</mo><mi>k</mi><mi>u</mi><mo stretchy="false">)</mo></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mi>G</mi><mi>′</mi></msup><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>,</mo><mspace width="1em" /><msubsup><mi>G</mi><mi>θ</mi><mi>′</mi></msubsup><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>+</mo><mi>ε</mi><mi>k</mi><mspace width="0.167em" /><mi>cos</mi><mo stretchy="false">(</mo><mi>k</mi><mi>u</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

The maximum state error is <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ε</mi></mrow></math> and the maximum slope error is <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ε</mi><mi>k</mi></mrow></math>. Hold ε at 0.05 and change <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi></mrow></math> from 15 to 30. What are the two slopes where the curves intersect at <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>u</mi><mo>=</mo><mi>π</mi><mo>/</mo><mi>k</mi></mrow></math>?

<figure data-adjoint-demo hidden style="margin:1.6em 0;padding:clamp(12px,3vw,24px);border:1px solid var(--line);background:white;border-radius:8px;font-size:15px;font-variant-numeric:tabular-nums">
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,255px),1fr));gap:10px 28px">
<label style="display:block"><span style="display:flex;justify-content:space-between;gap:1em"><span>Error amplitude ε</span><b data-amp-label>0.05</b></span><input data-epsilon type="range" min="0" max="0.10" step="0.01" value="0.05" style="display:block;width:100%;height:28px;accent-color:var(--green);cursor:pointer;margin:0"/></label>
<label style="display:block"><span style="display:flex;justify-content:space-between;gap:1em"><span>Angular frequency k</span><b data-freq-label>15</b></span><input data-frequency type="range" min="4" max="40" step="1" value="15" style="display:block;width:100%;height:28px;accent-color:var(--green);cursor:pointer;margin:0"/></label>
</div>
<div style="display:flex;flex-wrap:wrap;gap:5px 18px;margin:.7em 0 1em;font-size:14px;align-items:center">
<span><span style="display:inline-block;width:23px;margin-right:6px;vertical-align:middle;border-top:2px dashed #244a7f"></span>Process model</span>
<span><span style="display:inline-block;width:23px;margin-right:6px;vertical-align:middle;border-top:3px solid #087764"></span>Surrogate</span>
<button type="button" style="margin-left:auto;background:white;border:1px solid var(--line);color:var(--ink);padding:4px 12px;border-radius:5px;cursor:pointer">Reset</button>
</div>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,255px),1fr));gap:10px 28px">
<div>
<div style="display:flex;justify-content:space-between;align-items:baseline;gap:.4em;border-top:1px solid var(--line);padding-top:.7em"><strong style="font-size:1.08em">State</strong><span>Max error <b style="color:var(--green)" data-state-error>0.050</b></span></div>
<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="State" viewBox="0 0 320 180" data-state-chart style="display:block;width:100%;font-size:13px;overflow:visible">
<path d="M32 32H302 M32 88H302 M32 144H302 M167 32V144 M302 32V144" stroke="#dce3df" fill="none"/>
<path d="M32 18V144H302" stroke="#94a49f" fill="none"/>
<g fill="#4f5d58" text-anchor="end"><text x="23" y="36" data-top>1</text><text x="23" y="92">0.5</text><text x="23" y="148" data-bottom>0</text></g>
<g fill="#4f5d58" text-anchor="middle"><text x="32" y="164">0</text><text x="167" y="164">0.5</text><text x="302" y="164">1</text><text x="317" y="164" font-style="italic">u</text></g>
<path data-prediction stroke="#087764" stroke-width="2.4" fill="none" stroke-linejoin="round"/>
<path data-reference stroke="#244a7f" stroke-width="2" stroke-dasharray="6 4" fill="none"/>
<g data-focus><path d="M0 18V148" stroke="#915629" stroke-width="1.4" stroke-dasharray="3 3"/><circle data-actual-point r="5" fill="white" stroke="#244a7f" stroke-width="2"/><circle data-predicted-point r="3.6" fill="#087764" stroke="white" stroke-width="1"/></g>
</svg>
</div>
<div>
<div style="display:flex;justify-content:space-between;align-items:baseline;gap:.4em;border-top:1px solid var(--line);padding-top:.7em"><strong style="font-size:1.08em">Slope</strong><span>Max error <b style="color:var(--green)" data-slope-error>0.750</b></span></div>
<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Slope" viewBox="0 0 320 180" data-slope-chart style="display:block;width:100%;font-size:13px;overflow:visible">
<path d="M32 32H302 M32 88H302 M32 144H302 M167 32V144 M302 32V144" stroke="#dce3df" fill="none"/>
<path d="M32 18V144H302" stroke="#94a49f" fill="none"/>
<g fill="#4f5d58" text-anchor="end"><text x="23" y="36" data-top>1</text><text x="23" y="92">1</text><text x="23" y="148" data-bottom>0</text></g>
<g fill="#4f5d58" text-anchor="middle"><text x="32" y="164">0</text><text x="167" y="164">0.5</text><text x="302" y="164">1</text><text x="317" y="164" font-style="italic">u</text></g>
<path data-prediction stroke="#087764" stroke-width="2.4" fill="none" stroke-linejoin="round"/>
<path data-reference stroke="#244a7f" stroke-width="2" stroke-dasharray="6 4" fill="none"/>
<g data-focus><path d="M0 18V148" stroke="#915629" stroke-width="1.4" stroke-dasharray="3 3"/><circle data-actual-point r="5" fill="white" stroke="#244a7f" stroke-width="2"/><circle data-predicted-point r="3.6" fill="#087764" stroke="white" stroke-width="1"/></g>
</svg>
</div>
</div>
<div style="display:flex;flex-wrap:wrap;gap:4px 20px;font-size:14px;padding:10px 0;border-top:1px solid var(--line)" aria-live="polite" aria-atomic="true">
<span style="color:#814b22">u = π/k ≈ <b data-intersection>0.209</b></span>
<span>Process slope <b style="color:var(--blue)">1.000</b></span>
<span>Surrogate slope <b style="color:var(--green)" data-slope>0.250</b></span>
</div>
<figcaption style="color:var(--muted);font-size:14px">The vertical guide marks u = π/k, where the states agree. The vertical scale of the slope plot adjusts to ε and k.</figcaption>
</figure>

At <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi><mo>=</mo><mn>15</mn></mrow></math>, the surrogate slope at the intersection is 0.25. At <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi><mo>=</mo><mn>30</mn></mrow></math>, both models predict a state of π/30, but the true slope is 1 and the surrogate slope is −0.5. Here the state is the cost. One gradient descent step using the backpropagated gradient increases the control and raises the true cost.

## Why two gradients differ at the same predicted state

[Lundqvist, Hyvönen and Oliveira](https://arxiv.org/abs/2612.26388) trace this discrepancy to the sensitivity of the residual. Substitute the predicted state into the process equations and differentiate with respect to the control. All partial derivatives of <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>F</mi></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi></mrow></math> below are evaluated at <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">(</mo><msub><mi>y</mi><mi>θ</mi></msub><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math>.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>ℛ</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>F</mi><mo stretchy="false">(</mo><msub><mi>G</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>D</mi><mi>u</mi></msub><msub><mi>ℛ</mi><mi>θ</mi></msub><mo>=</mo><msub><mi>D</mi><mi>y</mi></msub><mi>F</mi><mspace width="0.167em" /><msub><mi>D</mi><mi>u</mi></msub><msub><mi>G</mi><mi>θ</mi></msub><mo>+</mo><msub><mi>D</mi><mi>u</mi></msub><mi>F</mi></mrow></math></div>
</div>

Backpropagation (BP) differentiates the cost through the network. The authors linearize the process equations at the predicted state and solve one linear adjoint equation for <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>p</mi><mi>θ</mi></msub></mrow></math>. Denote the resulting gradient by <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub></mrow></math>. A star denotes the adjoint of an operator.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>g</mi><mrow><mtext>BP</mtext></mrow></msub><mo>=</mo><msub><mi>D</mi><mi>u</mi></msub><mi>J</mi><mo>+</mo><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><msub><mi>G</mi><mi>θ</mi></msub><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>D</mi><mi>y</mi></msub><mi>J</mi></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">(</mo><msub><mi>D</mi><mi>y</mi></msub><mi>F</mi><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>p</mi><mi>θ</mi></msub><mo>=</mo><mo>−</mo><msub><mi>D</mi><mi>y</mi></msub><mi>J</mi></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub><mo>=</mo><msub><mi>D</mi><mi>u</mi></msub><mi>J</mi><mo>+</mo><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><mi>F</mi><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>p</mi><mi>θ</mi></msub></mrow></math></div>
</div>

Substitute the second equation for <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>y</mi></msub><mi>J</mi></mrow></math> in the first and subtract the third to obtain the identity in [Lemma 2](https://arxiv.org/pdf/2612.26388#page=9).

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>g</mi><mrow><mtext>BP</mtext></mrow></msub><mo>−</mo><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub><mo>=</mo><mo>−</mo><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><msub><mi>ℛ</mi><mi>θ</mi></msub><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>p</mi><mi>θ</mi></msub></mrow></math></div>
</div>

Penalizing the squared physics residual during training does not directly constrain how fast the residual changes with the control. The adjoint correction removes this sensitivity term from the cost gradient.

In the scalar example, <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>p</mi><mi>θ</mi></msub><mo>=</mo><mo>−</mo><mn>1</mn></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>u</mi></msub><mi>F</mi><mo>=</mo><mo>−</mo><mn>1</mn></mrow></math>, so the corrected gradient is always 1. With <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi><mo>=</mo><mn>30</mn></mrow></math> at <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>u</mi><mo>=</mo><mi>π</mi><mo>/</mo><mn>30</mn></mrow></math>, the residual is zero but its derivative is −1.5. This equals the difference between the gradients, <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo>−</mo><mn>0.5</mn><mo>−</mo><mn>1</mn><mo>=</mo><mo>−</mo><mn>1.5</mn></mrow></math>.

[The algorithm](https://arxiv.org/pdf/2612.26388#page=13) predicts the state at the current control in each iteration, skipping the nonlinear forward solve. If the residual penalty is <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>μ</mi><mo fence="false" stretchy="false">‖</mo><msub><mi>ℛ</mi><mi>θ</mi></msub><msup><mo fence="false" stretchy="false">‖</mo><mn>2</mn></msup></mrow></math>, the control update uses the corrected cost gradient plus the term below. Computing this term still requires differentiating through the network when μ is positive.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>2</mn><mi>μ</mi><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><msub><mi>ℛ</mi><mi>θ</mi></msub><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>ℛ</mi><mi>θ</mi></msub></mrow></math></div>
</div>

## How much can the residual tell us about gradient error?

Lemma 2 compares two gradients at the same predicted state. For optimization we want the gradient of the true reduced cost <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi><mo stretchy="false">(</mo><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math>, denoted by <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>g</mi><mrow><mtext>true</mtext></mrow></msub></mrow></math>. A state prediction error can change the solution of the adjoint equation.

Under [Assumptions 1(i), 2 and 3](https://arxiv.org/pdf/2612.26388#page=8), <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>F</mi></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi></mrow></math> are twice continuously differentiable. The state Jacobian <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>y</mi></msub><mi>F</mi></mrow></math> has a bounded inverse in a neighborhood of the true solution, and the prediction must lie in that neighborhood.

Within this neighborhood, the authors assume a residual bound on the state error. The cost, its state derivative and the gradient computed via the adjoint are Lipschitz continuous in the state. The same stability and Lipschitz constants must work across the admissible control range.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo fence="false" stretchy="false">‖</mo><msub><mi>y</mi><mi>θ</mi></msub><mo>−</mo><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="false">‖</mo><mo>≤</mo><msub><mi>C</mi><mrow><mtext>stab</mtext></mrow></msub><mo fence="false" stretchy="false">‖</mo><msub><mi>ℛ</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="false">‖</mo></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo fence="false" stretchy="false">‖</mo><msub><mi>g</mi><mrow><mtext>true</mtext></mrow></msub><mo>−</mo><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub><mo fence="false" stretchy="false">‖</mo><mo>≤</mo><msub><mi>L</mi><mi>G</mi></msub><msub><mi>C</mi><mrow><mtext>stab</mtext></mrow></msub><mo fence="false" stretchy="false">‖</mo><msub><mi>ℛ</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="false">‖</mo></mrow></math></div>
</div>

The gradient error is at most the state error times the Lipschitz constant <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>L</mi><mi>G</mi></msub></mrow></math>. Applying the first inequality gives the second, [Corollary 7](https://arxiv.org/pdf/2612.26388#page=14).

In a process with multiple steady states, predicting a different steady state exactly also gives zero residual. The residual alone cannot tell us whether we are near the intended solution. Near a bifurcation, the Jacobian can approach singularity and the norm of its inverse can grow large, leaving a loose error bound even for a small residual.

[Theorem 2](https://arxiv.org/pdf/2612.26388#page=14) fixes the neural operator. Suppose both the corrected cost gradient and the residual tend to zero along the iterates. If a subsequence of controls converges in norm to an admissible point, the true gradient vanishes there. This guarantees neither convergence of the iterates nor global optimality.

## Control error and computation time

The authors tested DeepONet and a Fourier neural operator (FNO) on eight optimal control problems involving the Duffing oscillator, the Allen-Cahn equation, a 2-D semilinear elliptic equation and the 2-D stationary Navier-Stokes equations.

For [Table II](https://arxiv.org/pdf/2612.26388#page=18), the authors selected each method’s penalty coefficient to minimize the relative <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>L</mi><mn>2</mn></msup></mrow></math> error against the control from the reference solver. On the five problems where the adjoint does not vanish, the ratio of backpropagation error to corrected error ranged from 4.6 to 34.7. The abstract rounds the upper end to 35.

<div style="margin:1.2em 0;overflow-x:auto"><table style="border-collapse:collapse;width:100%;font-size:0.91em;font-variant-numeric:tabular-nums"><caption style="text-align:left;padding:0 0 .5em;color:var(--muted)">Relative control error at each method’s best tested penalty</caption><thead><tr><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Problem</th><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Model</th><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">BP</th><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">Corrected</th></tr></thead><tbody><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Duffing terminal cost</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">FNO</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">1.82%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">0.052%</td></tr><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Allen-Cahn tracking</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">DeepONet</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">7.82%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">1.68%</td></tr><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Allen-Cahn tracking</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">FNO</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">14.6%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">2.40%</td></tr><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Allen-Cahn recovery</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">FNO</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">15.6%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">36.9%</td></tr></tbody></table></div>

Even with the same FNO on the Allen-Cahn equation, the ranking reverses between tracking a target state and recovering a control. When the adjoint is small, as in the recovery problems, the two gradients can be close even if the residual is sensitive to the control.

[Table V](https://arxiv.org/pdf/2612.26388#page=25) measures the time until relative control error first drops below 5% or 2% on the elliptic and Navier-Stokes tracking problems. With the same optimizer, the corrected method was up to 2.5 times as fast as the classical adjoint method. These timings exclude network training.

How long did L-BFGS on a GPU take to get below 2% on the elliptic problem? On the 64 × 64 grid, the classical adjoint took 14.5 ms and the corrected DeepONet took 5.68 ms. The order reversed on the 253 × 253 grid, with times of 24.0 ms and 26.3 ms, respectively.

<!-- ko -->

제어입력을 조금 줄여야 비용이 내려가는 운전점에서 신경망을 미분했더니 오히려 늘려야 한다는 결과가 나왔다고 하자. 그 점에서 신경망이 공정 상태를 정확히 맞혔고 물리 방정식의 잔차도 0이라면 이런 일이 가능할까?

## 잔차가 0인 점에서 기울기가 뒤집히는 예

제어입력 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>u</mi></mrow></math>로 공정 상태 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>y</mi></mrow></math>를 조절해 비용 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi></mrow></math>를 최소화한다고 하자.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mo>min</mo><mrow><mi>u</mi><mo>,</mo><mi>y</mi></mrow></msub><mtext> </mtext><mi>J</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mspace width="1em" /><mtext>s.t.</mtext><mspace width="1em" /><mi>F</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mn>0</mn></mrow></math></div>
</div>

제어입력마다 공정 방정식을 풀어 얻는 상태를 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math>라 쓰자. 비선형 방정식을 매번 푸는 데 시간이 많이 들면 학습을 마친 신경 연산자(neural operator)로 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>y</mi><mi>θ</mi></msub><mo>=</mo><msub><mi>G</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math>를 예측할 수 있다. 최적화에는 제어입력이 조금 달라질 때 상태가 얼마나 변하는지도 필요하다.

직접 계산해 보자. <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>0</mn><mo>≤</mo><mi>u</mi><mo>≤</mo><mn>1</mn></mrow></math>에서 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>F</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>y</mi><mo>−</mo><mi>u</mi></mrow></math>, <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi><mo stretchy="false">(</mo><mi>y</mi><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>y</mi></mrow></math>로 두자. 실제 상태에 진폭이 작은 사인파를 더해 서로게이트를 만들고 두 함수를 미분한다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>u</mi><mo>,</mo><mspace width="1em" /><msub><mi>G</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>u</mi><mo>+</mo><mi>ε</mi><mspace width="0.167em" /><mi>sin</mi><mo stretchy="false">(</mo><mi>k</mi><mi>u</mi><mo stretchy="false">)</mo></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mi>G</mi><mi>′</mi></msup><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>,</mo><mspace width="1em" /><msubsup><mi>G</mi><mi>θ</mi><mi>′</mi></msubsup><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mn>1</mn><mo>+</mo><mi>ε</mi><mi>k</mi><mspace width="0.167em" /><mi>cos</mi><mo stretchy="false">(</mo><mi>k</mi><mi>u</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

상태의 최대 오차는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ε</mi></mrow></math>, 기울기의 최대 오차는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ε</mi><mi>k</mi></mrow></math>다. ε = 0.05로 두고 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi></mrow></math>만 15에서 30으로 바꿔 보자. 두 곡선이 만나는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>u</mi><mo>=</mo><mi>π</mi><mo>/</mo><mi>k</mi></mrow></math>에서 각각의 기울기는 얼마일까?

<figure data-adjoint-demo hidden style="margin:1.6em 0;padding:clamp(12px,3vw,24px);border:1px solid var(--line);background:white;border-radius:8px;font-size:15px;font-variant-numeric:tabular-nums">
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,255px),1fr));gap:10px 28px">
<label style="display:block"><span style="display:flex;justify-content:space-between;gap:1em"><span>오차 진폭 ε</span><b data-amp-label>0.05</b></span><input data-epsilon type="range" min="0" max="0.10" step="0.01" value="0.05" style="display:block;width:100%;height:28px;accent-color:var(--green);cursor:pointer;margin:0"/></label>
<label style="display:block"><span style="display:flex;justify-content:space-between;gap:1em"><span>각진동수 k</span><b data-freq-label>15</b></span><input data-frequency type="range" min="4" max="40" step="1" value="15" style="display:block;width:100%;height:28px;accent-color:var(--green);cursor:pointer;margin:0"/></label>
</div>
<div style="display:flex;flex-wrap:wrap;gap:5px 18px;margin:.7em 0 1em;font-size:14px;align-items:center">
<span><span style="display:inline-block;width:23px;margin-right:6px;vertical-align:middle;border-top:2px dashed #244a7f"></span>공정 모델</span>
<span><span style="display:inline-block;width:23px;margin-right:6px;vertical-align:middle;border-top:3px solid #087764"></span>서로게이트</span>
<button type="button" style="margin-left:auto;background:white;border:1px solid var(--line);color:var(--ink);padding:4px 12px;border-radius:5px;cursor:pointer">초기화</button>
</div>
<div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,255px),1fr));gap:10px 28px">
<div>
<div style="display:flex;justify-content:space-between;align-items:baseline;gap:.4em;border-top:1px solid var(--line);padding-top:.7em"><strong style="font-size:1.08em">상태</strong><span>최대 오차 <b style="color:var(--green)" data-state-error>0.050</b></span></div>
<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="상태" viewBox="0 0 320 180" data-state-chart style="display:block;width:100%;font-size:13px;overflow:visible">
<path d="M32 32H302 M32 88H302 M32 144H302 M167 32V144 M302 32V144" stroke="#dce3df" fill="none"/>
<path d="M32 18V144H302" stroke="#94a49f" fill="none"/>
<g fill="#4f5d58" text-anchor="end"><text x="23" y="36" data-top>1</text><text x="23" y="92">0.5</text><text x="23" y="148" data-bottom>0</text></g>
<g fill="#4f5d58" text-anchor="middle"><text x="32" y="164">0</text><text x="167" y="164">0.5</text><text x="302" y="164">1</text><text x="317" y="164" font-style="italic">u</text></g>
<path data-prediction stroke="#087764" stroke-width="2.4" fill="none" stroke-linejoin="round"/>
<path data-reference stroke="#244a7f" stroke-width="2" stroke-dasharray="6 4" fill="none"/>
<g data-focus><path d="M0 18V148" stroke="#915629" stroke-width="1.4" stroke-dasharray="3 3"/><circle data-actual-point r="5" fill="white" stroke="#244a7f" stroke-width="2"/><circle data-predicted-point r="3.6" fill="#087764" stroke="white" stroke-width="1"/></g>
</svg>
</div>
<div>
<div style="display:flex;justify-content:space-between;align-items:baseline;gap:.4em;border-top:1px solid var(--line);padding-top:.7em"><strong style="font-size:1.08em">기울기</strong><span>최대 오차 <b style="color:var(--green)" data-slope-error>0.750</b></span></div>
<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="기울기" viewBox="0 0 320 180" data-slope-chart style="display:block;width:100%;font-size:13px;overflow:visible">
<path d="M32 32H302 M32 88H302 M32 144H302 M167 32V144 M302 32V144" stroke="#dce3df" fill="none"/>
<path d="M32 18V144H302" stroke="#94a49f" fill="none"/>
<g fill="#4f5d58" text-anchor="end"><text x="23" y="36" data-top>1</text><text x="23" y="92">1</text><text x="23" y="148" data-bottom>0</text></g>
<g fill="#4f5d58" text-anchor="middle"><text x="32" y="164">0</text><text x="167" y="164">0.5</text><text x="302" y="164">1</text><text x="317" y="164" font-style="italic">u</text></g>
<path data-prediction stroke="#087764" stroke-width="2.4" fill="none" stroke-linejoin="round"/>
<path data-reference stroke="#244a7f" stroke-width="2" stroke-dasharray="6 4" fill="none"/>
<g data-focus><path d="M0 18V148" stroke="#915629" stroke-width="1.4" stroke-dasharray="3 3"/><circle data-actual-point r="5" fill="white" stroke="#244a7f" stroke-width="2"/><circle data-predicted-point r="3.6" fill="#087764" stroke="white" stroke-width="1"/></g>
</svg>
</div>
</div>
<div style="display:flex;flex-wrap:wrap;gap:4px 20px;font-size:14px;padding:10px 0;border-top:1px solid var(--line)" aria-live="polite" aria-atomic="true">
<span style="color:#814b22">u = π/k ≈ <b data-intersection>0.209</b></span>
<span>공정 기울기 <b style="color:var(--blue)">1.000</b></span>
<span>서로게이트 기울기 <b style="color:var(--green)" data-slope>0.250</b></span>
</div>
<figcaption style="color:var(--muted);font-size:14px">세로 점선은 두 상태가 일치하는 u = π/k를 표시한다. 기울기 그래프의 세로축 범위는 ε과 k에 따라 달라진다.</figcaption>
</figure>

교점에서 서로게이트의 기울기는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi><mo>=</mo><mn>15</mn></mrow></math>일 때 0.25다. <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi><mo>=</mo><mn>30</mn></mrow></math>이면 두 모델 모두 상태를 π/30으로 예측하지만 실제 기울기는 1, 서로게이트의 기울기는 −0.5다. 이 예에서는 비용이 곧 상태다. 역전파로 구한 기울기를 써서 경사하강법을 한 번 적용하면 제어입력이 늘고 실제 비용도 오른다.

## 같은 예측값에서 두 기울기가 갈리는 이유

[Lundqvist, Hyvönen, Oliveira](https://arxiv.org/abs/2612.26388)는 이 차이를 잔차의 민감도로 설명한다. 예측값을 공정 방정식에 대입하고 제어입력으로 미분해 보자. 여기서 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>F</mi></mrow></math>와 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi></mrow></math>의 편미분은 모두 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">(</mo><msub><mi>y</mi><mi>θ</mi></msub><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math>에서 계산한다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>ℛ</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>=</mo><mi>F</mi><mo stretchy="false">(</mo><msub><mi>G</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>D</mi><mi>u</mi></msub><msub><mi>ℛ</mi><mi>θ</mi></msub><mo>=</mo><msub><mi>D</mi><mi>y</mi></msub><mi>F</mi><mspace width="0.167em" /><msub><mi>D</mi><mi>u</mi></msub><msub><mi>G</mi><mi>θ</mi></msub><mo>+</mo><msub><mi>D</mi><mi>u</mi></msub><mi>F</mi></mrow></math></div>
</div>

역전파(BP)는 신경망을 거쳐 비용을 미분한다. 연구진은 예측 상태에서 공정 방정식을 선형화하고 수반방정식(adjoint equation)을 한 번 풀어 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>p</mi><mi>θ</mi></msub></mrow></math>를 구했다. 이 값으로 계산한 기울기를 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub></mrow></math>라 쓰자. 별표는 수반 연산을 나타낸다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>g</mi><mrow><mtext>BP</mtext></mrow></msub><mo>=</mo><msub><mi>D</mi><mi>u</mi></msub><mi>J</mi><mo>+</mo><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><msub><mi>G</mi><mi>θ</mi></msub><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>D</mi><mi>y</mi></msub><mi>J</mi></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">(</mo><msub><mi>D</mi><mi>y</mi></msub><mi>F</mi><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>p</mi><mi>θ</mi></msub><mo>=</mo><mo>−</mo><msub><mi>D</mi><mi>y</mi></msub><mi>J</mi></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub><mo>=</mo><msub><mi>D</mi><mi>u</mi></msub><mi>J</mi><mo>+</mo><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><mi>F</mi><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>p</mi><mi>θ</mi></msub></mrow></math></div>
</div>

첫 식의 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>y</mi></msub><mi>J</mi></mrow></math>에 두 번째 식을 대입하고 마지막 식을 빼면 [보조정리 2](https://arxiv.org/pdf/2612.26388#page=9)의 등식을 얻는다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>g</mi><mrow><mtext>BP</mtext></mrow></msub><mo>−</mo><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub><mo>=</mo><mo>−</mo><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><msub><mi>ℛ</mi><mi>θ</mi></msub><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>p</mi><mi>θ</mi></msub></mrow></math></div>
</div>

물리 방정식의 잔차를 제곱해 학습 손실에 넣어도 잔차가 제어입력에 따라 얼마나 빠르게 변하는지는 직접 제한하지 않는다. 수반 보정은 비용의 기울기에서 이 민감도 항을 없앤다.

앞의 예에서는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>p</mi><mi>θ</mi></msub><mo>=</mo><mo>−</mo><mn>1</mn></mrow></math>이고 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>u</mi></msub><mi>F</mi><mo>=</mo><mo>−</mo><mn>1</mn></mrow></math>이므로 보정한 기울기는 항상 1이다. <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi><mo>=</mo><mn>30</mn></mrow></math>일 때 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>u</mi><mo>=</mo><mi>π</mi><mo>/</mo><mn>30</mn></mrow></math>에서 잔차는 0이지만 잔차의 기울기는 −1.5다. 두 기울기의 차이 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo>−</mo><mn>0.5</mn><mo>−</mo><mn>1</mn><mo>=</mo><mo>−</mo><mn>1.5</mn></mrow></math>와 일치한다.

[논문의 알고리즘](https://arxiv.org/pdf/2612.26388#page=13)은 매 반복에서 현재 제어입력으로 상태를 예측하므로 비선형 상태방정식을 다시 풀 필요가 없다. 다만 잔차 페널티를 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>μ</mi><mo fence="false" stretchy="false">‖</mo><msub><mi>ℛ</mi><mi>θ</mi></msub><msup><mo fence="false" stretchy="false">‖</mo><mn>2</mn></msup></mrow></math>로 두면 보정한 비용 기울기에 다음 항을 더해 제어입력을 갱신한다. μ가 양수면 이 항을 구할 때 여전히 신경망을 미분해야 한다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>2</mn><mi>μ</mi><mo stretchy="false">(</mo><msub><mi>D</mi><mi>u</mi></msub><msub><mi>ℛ</mi><mi>θ</mi></msub><msup><mo stretchy="false">)</mo><mo>∗</mo></msup><msub><mi>ℛ</mi><mi>θ</mi></msub></mrow></math></div>
</div>

## 잔차로 기울기 오차를 어디까지 알 수 있을까?

보조정리 2는 같은 예측 상태에서 두 기울기를 비교한다. 최적화에 필요한 값은 공정 방정식을 풀어 구한 비용 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi><mo stretchy="false">(</mo><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo>,</mo><mi>u</mi><mo stretchy="false">)</mo></mrow></math>의 기울기 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>g</mi><mrow><mtext>true</mtext></mrow></msub></mrow></math>다. 상태 예측에 오차가 있으면 수반방정식의 해도 달라질 수 있다.

논문의 [가정 1(i), 2, 3](https://arxiv.org/pdf/2612.26388#page=8)에 따르면 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>F</mi></mrow></math>와 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>J</mi></mrow></math>는 두 번 연속 미분 가능하다. 실제 해 근방에서 상태 야코비안 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>y</mi></msub><mi>F</mi></mrow></math>의 역이 존재하고 유계이며, 예측 상태도 이 근방에 있어야 한다.

이 근방에서는 잔차로 상태 오차를 제한할 수 있다고 가정한다. 비용과 그 상태 미분, 수반방정식으로 구한 기울기는 상태에 대해 립시츠 연속이고, 안정성 상수와 립시츠 상수는 허용한 제어입력 범위 전체에 공통으로 적용한다.

<div style="overflow-x:auto;margin:1.15em 0">
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo fence="false" stretchy="false">‖</mo><msub><mi>y</mi><mi>θ</mi></msub><mo>−</mo><mi>G</mi><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="false">‖</mo><mo>≤</mo><msub><mi>C</mi><mrow><mtext>stab</mtext></mrow></msub><mo fence="false" stretchy="false">‖</mo><msub><mi>ℛ</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="false">‖</mo></mrow></math></div>
<div style="min-width:max-content;padding:.3em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo fence="false" stretchy="false">‖</mo><msub><mi>g</mi><mrow><mtext>true</mtext></mrow></msub><mo>−</mo><msub><mi>g</mi><mrow><mtext>adj</mtext></mrow></msub><mo fence="false" stretchy="false">‖</mo><mo>≤</mo><msub><mi>L</mi><mi>G</mi></msub><msub><mi>C</mi><mrow><mtext>stab</mtext></mrow></msub><mo fence="false" stretchy="false">‖</mo><msub><mi>ℛ</mi><mi>θ</mi></msub><mo stretchy="false">(</mo><mi>u</mi><mo stretchy="false">)</mo><mo fence="false" stretchy="false">‖</mo></mrow></math></div>
</div>

기울기 오차는 상태 오차에 립시츠 상수 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>L</mi><mi>G</mi></msub></mrow></math>를 곱한 값 이하이므로 첫 번째 부등식에서 두 번째 부등식([따름정리 7](https://arxiv.org/pdf/2612.26388#page=14))이 따라온다.

정상상태가 여럿인 공정이라면 다른 정상상태를 정확히 예측해도 잔차가 0이다. 잔차만으로는 원하는 해 근방에 들어왔는지 알 수 없다. 분기점 근처에서 야코비안이 특이행렬에 가까워져 역행렬의 노름이 커지면 작은 잔차에도 오차 상한이 클 수 있다.

[정리 2](https://arxiv.org/pdf/2612.26388#page=14)에서 신경 연산자는 고정한다. 반복 과정에서 보정한 비용 기울기와 잔차가 모두 0으로 가고, 제어입력의 어떤 부분수열이 허용 범위 안의 한 점으로 노름 수렴하면 그 점에서 원래 문제의 기울기도 0이다. 이 조건으로 반복의 수렴이나 전역최적성까지 보장할 수는 없다.

## 제어입력 오차와 계산 시간

연구진은 Duffing 진동자, Allen-Cahn 방정식, 2차원 반선형 타원형 방정식, 2차원 정상 Navier-Stokes 방정식으로 최적제어 문제 8개를 구성해 DeepONet과 Fourier neural operator(FNO)를 시험했다.

[표 II](https://arxiv.org/pdf/2612.26388#page=18)에서는 기준 해석기로 구한 제어입력과의 상대 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>L</mi><mn>2</mn></msup></mrow></math> 오차가 가장 작아지는 페널티 계수를 방법별로 골랐다. 수반변수가 0으로 가지 않는 다섯 문제에서 역전파 오차를 보정 후 오차로 나눈 값은 4.6에서 34.7 사이였다. 초록에서는 최댓값을 35로 반올림했다.

<div style="margin:1.2em 0;overflow-x:auto"><table style="border-collapse:collapse;width:100%;font-size:0.91em;font-variant-numeric:tabular-nums"><caption style="text-align:left;padding:0 0 .5em;color:var(--muted)">제어입력 상대 오차, 각 방법에서 시험한 페널티 중 오차가 가장 작은 경우</caption><thead><tr><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">문제</th><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">모델</th><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">역전파</th><th scope="col" style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">수반 보정</th></tr></thead><tbody><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Duffing 종단 비용</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">FNO</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">1.82%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">0.052%</td></tr><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Allen-Cahn 추종</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">DeepONet</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">7.82%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">1.68%</td></tr><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Allen-Cahn 추종</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">FNO</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">14.6%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">2.40%</td></tr><tr><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">Allen-Cahn 복원</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:left">FNO</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">15.6%</td><td style="padding:.45em clamp(.22em,1vw,.5em);border-bottom:1px solid var(--line);text-align:right">36.9%</td></tr></tbody></table></div>

같은 FNO로 Allen-Cahn 방정식을 풀어도 목표 상태를 추종할 때와 제어입력을 복원할 때 결과가 뒤바뀐다. 복원 문제처럼 수반변수가 작아지면 잔차의 민감도가 커도 두 기울기의 차이는 작을 수 있다.

[표 V](https://arxiv.org/pdf/2612.26388#page=25)에서는 타원형 방정식과 Navier-Stokes 방정식의 추종 문제에서 제어입력 상대 오차가 처음 5% 또는 2% 미만으로 떨어질 때까지 걸린 시간을 쟀다. 같은 최적화 알고리즘을 썼을 때 고전적 수반법 대비 최대 2.5배 빨랐다. 신경망 학습 시간은 제외했다.

타원형 문제를 GPU에서 L-BFGS로 풀어 오차를 2% 미만으로 낮추는 데 얼마나 걸렸을까? 64 × 64 격자에서는 고전적 수반법이 14.5 ms, 보정한 DeepONet이 5.68 ms 걸렸다. 253 × 253 격자에서는 각각 24.0 ms와 26.3 ms로 순서가 바뀌었다.

<script>
(() => {
  const panels = document.querySelectorAll('[data-adjoint-demo]');
  const select = (element, key) => element.querySelector('[data-' + key + ']');
  const format = value => value.toFixed(3).replace('-', '−');

  function draw(svg, epsilon, k, slope) {
    const amplitude = epsilon * k;
    const radius = Math.max(1, Math.ceil(amplitude - 1e-10));
    const low = slope ? 1 - radius : 0;
    const high = slope ? 1 + radius : 1;
    const x = u => 32 + 270 * u;
    // Keep some space above and below the ticks for the oscillating state.
    const y = v => 144 - 112 * (v - low) / (high - low);
    const base = u => slope ? 1 : u;
    const prediction = u => slope ? 1 + amplitude * Math.cos(k*u) : u + epsilon * Math.sin(k*u);
    const path = Array.from({length: 401}, (_, i) => {
      const u = i / 400;
      return (i ? 'L' : 'M') + x(u).toFixed(2) + ' ' + y(prediction(u)).toFixed(2);
    });
    select(svg, 'prediction').setAttribute('d', path.join(' '));
    select(svg, 'reference').setAttribute('d', slope ? 'M32 88H302' : 'M32 144L302 32');
    select(svg, 'top').textContent = high;
    select(svg, 'bottom').textContent = String(low).replace('-', '−');
    const u = Math.PI / k;
    select(svg, 'focus').setAttribute('transform', 'translate(' + x(u) + ',0)');
    select(svg, 'actual-point').setAttribute('cy', y(base(u)));
    select(svg, 'predicted-point').setAttribute('cy', y(prediction(u)));
  }

  function update(epsilon, k) {
    for (const panel of panels) {
      select(panel, 'epsilon').value = epsilon;
      select(panel, 'frequency').value = k;
      select(panel, 'amp-label').textContent = epsilon.toFixed(2);
      select(panel, 'freq-label').textContent = k;
      select(panel, 'state-error').textContent = format(epsilon);
      select(panel, 'slope-error').textContent = format(epsilon * k);
      select(panel, 'intersection').textContent = format(Math.PI / k);
      select(panel, 'slope').textContent = format(1 - epsilon * k);
      draw(select(panel, 'state-chart'), epsilon, k, false);
      draw(select(panel, 'slope-chart'), epsilon, k, true);
    }
  }

  for (const panel of panels) {
    panel.addEventListener('input', () => update(
      select(panel, 'epsilon').valueAsNumber,
      select(panel, 'frequency').valueAsNumber
    ));
    panel.querySelector('button').addEventListener('click', () => update(0.05, 15));
  }
  update(0.05, 15);
  for (const panel of panels) panel.hidden = false;
})();
</script>

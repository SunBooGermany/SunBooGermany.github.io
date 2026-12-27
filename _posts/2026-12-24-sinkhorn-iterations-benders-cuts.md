---
layout: post
title: "GPU-Accelerated Benders Decomposition with Optimal Transport Subproblems"
title_ko: "GPU-Accelerated Benders Decomposition with Optimal Transport Subproblems"
date: 2026-12-24
category: stochastic-nonlinear-optimization
category_label: "Mathematical Optimization"
research_group: algorithmic_reviews
research_category: stochastic-nonlinear-optimization
research_category_label: "Mathematical Optimization"
application_category: ""
application_category_label: ""
method_category: "stochastic-nonlinear-optimization"
method_category_label: "Mathematical Optimization"
paper_title: "GPU-Accelerated Benders Decomposition with Optimal Transport Subproblems"
authors: "Kaiwen Fang, Hanbin Yang, Geunyeong Byeon, Jingfeng Wang"
venue: "arXiv preprint"
year: "2026"
doi: ""
arxiv: "2612.32874"
source_url: "https://arxiv.org/pdf/2612.32874"
tags:
  - "Benders decomposition"
  - "optimal transport"
  - "Sinkhorn scaling"
  - "cut strengthening"
  - "GPU acceleration"
  - "Bregman-Dykstra"
  - "reduced costs"
excerpt: "Even a general LP can yield a Benders cut before we know the optimal cost. What makes a GPU particularly useful when the subproblem is an optimal transport problem?"
excerpt_ko: "일반적인 선형계획 문제에서도 최적해를 찾기 전에 Benders 컷을 만들 수 있다. 그렇다면 하위 문제가 최적수송 문제일 때 GPU가 특히 유리한 이유는 뭘까?"
language: "en-ko"
has_korean_note: false
---

In the hub location experiments of [Fang et al.](https://arxiv.org/abs/2612.32874), evaluating one choice of hubs took 38.99 seconds on average with a GPU. Giving the same GPU an extra task, strengthening the Benders cut, brought that down to 6.34 seconds. Why did more work save time?

## Do we need to solve a general LP to optimality?

Suppose the master proposes a design <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover></mrow></math> and estimates its operating cost at <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math>. Consider a linear programming (LP) subproblem in which only the right-hand side depends on the design. Assume every admissible design allows feasible operation at a finite minimum cost.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>Q</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><msub><mo>min</mo><mrow><mi>y</mi><mo>≥</mo><mn>0</mn></mrow></msub><mo stretchy="false">{</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>y</mi><mo>∣</mo><mi>A</mi><mi>y</mi><mo>=</mo><mi>b</mi><mo>−</mo><mi>B</mi><mi>x</mi><mo stretchy="false">}</mo></mrow></math></div>
</div>

Any vector satisfying the dual constraints <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msup><mi>A</mi><mo>⊤</mo></msup><mi>π</mi><mo>≤</mo><mi>c</mi></mrow></math> gives a lower bound on operating costs for every design. Fix such a vector <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>π</mi></mrow></math>.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">(</mo><mi>b</mi><mo>−</mo><mi>B</mi><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>π</mi><mo>≤</mo><mi>Q</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

Then <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>η</mi><mo>≥</mo><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math> is a [valid Benders cut](https://arxiv.org/pdf/2612.32874#page=7). If the master budgets 100 and the bound is 70, the candidate still satisfies the cut. Raise the bound to 110 and we know the budget falls short, even if the minimum cost is still unknown.

Once the bound exceeds the estimate, we can stop evaluating this candidate and add the cut. [Zakeri et al. (2000)](https://doi.org/10.1137/S1052623497318700) studied this early stopping rule. In optimal transport (OT), what makes it cheap to find **a bound high enough to rule out the candidate**?

## What happens when we raise two dual variables at once?

Suppose <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>π</mi><mn>1</mn></msub><mo>+</mo><msub><mi>π</mi><mn>2</mn></msub><mo>≤</mo><mn>10</mn></mrow></math> and both variables equal 4. With either variable fixed at 4, we can raise the other to 6. If the GPU raises both to 6 at once, their sum reaches 12 and violates the constraint.

Consider the OT problem of meeting supply and demand at minimum cost. If shipping one unit from origin <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>i</mi></mrow></math> to destination <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>j</mi></mrow></math> costs <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>, the dual constraints look much the same.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>+</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo>≤</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mspace width="2em" /><mo>∀</mo><mi>i</mi><mo>,</mo><mi>j</mi></mrow></math></div>
</div>

Raising origin and destination variables at once could cause the same problem. But **no constraint contains the dual variables of two different origins**. Fix the destination variables <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi></mrow></math> and each origin can independently compute how far to raise <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math>.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>←</mo><msub><mo>min</mo><mi>j</mi></msub><mo stretchy="false">(</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>−</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo stretchy="false">)</mo></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>ψ</mi><mi>j</mi></msub><mo>←</mo><msub><mo>min</mo><mi>i</mi></msub><mo stretchy="false">(</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>−</mo><msub><mi>φ</mi><mi>i</mi></msub><mo stretchy="false">)</mo></mrow></math></div>
</div>

The first update raises <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math> by the smallest reduced cost in its row. The GPU finds the row minima in parallel, then uses the new <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>φ</mi></mrow></math> to find the column minima in parallel. [These two passes](https://arxiv.org/pdf/2612.32874#page=16) strengthen the cut while preserving dual feasibility. A general LP need not admit such a partition into two blocks.

Assume positive supplies <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow></math> and demands <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow></math>. The formula for the cost bound shows why raising the dual variables strengthens the cut.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mi>a</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>φ</mi><mo>+</mo><mi>b</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>ψ</mi></mrow></math></div>
</div>

For any starting vector <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi></mrow></math>, the first update alone gives a dual feasible solution. Even after both updates there is no guarantee of dual optimality. Start with <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi><mo>=</mo><mn>0</mn></mrow></math> and apply just the first update. The resulting bound prices each origin’s entire supply at the cost of shipping to its cheapest destination, regardless of how much that destination needs.

## If minima suffice, why run Sinkhorn iterations?

The authors start from dual variables obtained by alternately matching supply and demand. Let total flow be one and write <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math> for the flow on each route. Subtract <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math> from the transport cost, where <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math> is the entropy of the transport plan. For <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mo>&#x0003E;</mo><mn>0</mn></mrow></math> the minimizer has the following form.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msub><mi>r</mi><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub><mo>,</mo><mspace width="2em" /><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msup><mi>e</mi><mrow><mo>−</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>/</mo><mi>ε</mi></mrow></msup></mrow></math></div>
</div>

[Sinkhorn scaling](https://arxiv.org/pdf/2612.32874#page=12) computes <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math> to match row sums to supplies, then <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math> to match column sums to demands. The column update can disturb the row sums, so the two steps repeat.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>r</mi><mi>i</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>j</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub></mrow></mfrac></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>s</mi><mi>j</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>r</mi><mi>i</mi></msub></mrow></mfrac></mrow></math></div>
</div>

This time the GPU computes sums along rows and columns. Each row reads the same <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math> but updates only its own <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>r</mi><mi>i</mi></msub></mrow></math>. The GPU processes many rows in parallel and splits the work within each row across threads.

Stop after a single row update. Even if some demands remain unmet, total flow is one, so <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><mn>1</mn></mrow></math>. Set <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>r</mi><mi>i</mi></msub></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>s</mi><mi>j</mi></msub></mrow></math>. Taking logarithms in the expression for the flow gives

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>+</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>+</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math></div>
</div>

**The scaling factors already give a feasible solution to the original LP dual**, even when the transport plan fails to meet demand.

At fixed <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi></mrow></math>, this bound can rise only as far as the [regularized optimal value](https://arxiv.org/pdf/2612.32874#page=14) <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub></mrow></math>. If <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≤</mo><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover><mo>&#x0003C;</mo><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math>, this bound can never rule out the candidate, however fast the GPU runs.

How much can we gain by taking a minimum along each row now? We have just matched the row sums, so <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>a</mi><mi>i</mi></msub></mrow></math>. Each route’s reduced cost <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math> is therefore at least <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub></mrow></math>. Weighting the increases by supply gives a [lower bound on the gain](https://arxiv.org/pdf/2612.32874#page=17).

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>Δ</mi><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≥</mo><mo>−</mo><mi>ε</mi><munder><mo>∑</mo><mi>i</mi></munder><msub><mi>a</mi><mi>i</mi></msub><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>a</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

Raising the dual variables left every shipment unchanged. If the new bound exceeds the master’s estimate, we have still saved an LP solve on the CPU.

## What runs in parallel with a single scenario?

In stochastic programming we can solve scenario subproblems in parallel. In the hub experiments each candidate has just one transport LP. With 200 origins, 50 hubs and 800 destinations, that LP contains eight million routes.

Routes through a hub share its capacity. After matching supplies by origin and demands by destination, we can sum flows through all hubs in parallel. For each hub the Bregman–Dykstra iteration undoes the previous scaling and scales down only if the flow exceeds capacity. Total flow may then differ from one, so the authors [adjust the dual variables](https://arxiv.org/pdf/2612.32874#page=21) before forming a cut.

Route costs stay fixed when the [CPU sends the next candidate](https://arxiv.org/pdf/2612.32874#page=10), so the GPU reuses its arrays. To check the cut for a [choice of hubs](https://arxiv.org/pdf/2612.32874#page=54), the CPU needs just 50 coefficients and a constant.

For [this method](https://arxiv.org/pdf/2612.32874#page=18) to apply directly, the equalities must fix a positive total allocation for each design. Within each constraint the variables must have the same positive coefficient. Constraints processed in parallel must share no variables. A limit on total output per machine fits this pattern. A limit on machine hours with [processing times that vary by product](https://arxiv.org/pdf/2612.32874#page=52) gives unequal coefficients, so the same scaling rule no longer applies directly.

## How much time did the GPU and stronger cuts each save?

A feasible plan costing at most <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math> would [certify that no cut is violated](https://arxiv.org/pdf/2612.32874#page=9). The [experiments](https://arxiv.org/pdf/2612.32874#page=56) skipped this test. Whenever the OT cut failed to rule out a candidate, the CPU solved the original LP to optimality.

<figure style="margin:1.5em 0;line-height:1.45">
<table style="border-collapse:collapse;width:100%;table-layout:fixed;font-size:clamp(12px,2.6vw,15px);text-align:left;font-variant-numeric:tabular-nums">
<caption style="font-size:1.06em;font-weight:650;text-align:left;padding-bottom:.7em">Subproblem evaluation on 50 hub location instances</caption>
<colgroup><col style="width:27%"><col style="width:17%"><col style="width:34%"><col style="width:22%"></colgroup>
<thead style="background:var(--green-soft);color:var(--green)"><tr>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:left">Evaluation</th>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:left">Device</th>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:right">Per candidate</th>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:right">Solved in 1 h</th>
</tr></thead>
<tbody style="border-bottom:1px solid var(--line)">
<tr>
<th scope="rowgroup" rowspan="2" style="padding:.52em .32em;word-break:keep-all">Always solve LP</th>
<th scope="row" style="padding:.48em .32em;font-weight:500">CPU</th>
<td style="padding:.48em .32em;text-align:right">44.17 s<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:100.0%;background:#8b9f99"></span></span></td>
<td style="text-align:right;padding:.48em .32em">32 / 50</td></tr>
<tr>
<th scope="row" style="padding:.48em .32em;font-weight:500">GPU</th>
<td style="padding:.48em .32em;text-align:right">26.39 s<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:59.75%;background:var(--green)"></span></span></td>
<td style="text-align:right;padding:.48em .32em">37 / 50</td></tr>
</tbody>
<tbody style="border-bottom:1px solid var(--line)">
<tr>
<th scope="rowgroup" rowspan="2" style="padding:.52em .32em;word-break:keep-all">OT, raw cut</th>
<th scope="row" style="padding:.48em .32em;font-weight:500">CPU</th>
<td style="padding:.48em .32em;text-align:right">43.76 s<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:99.07%;background:#8b9f99"></span></span></td>
<td style="text-align:right;padding:.48em .32em">28 / 50</td></tr>
<tr>
<th scope="row" style="padding:.48em .32em;font-weight:500">GPU</th>
<td style="padding:.48em .32em;text-align:right">38.99 s<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:88.27%;background:var(--green)"></span></span></td>
<td style="text-align:right;padding:.48em .32em">30 / 50</td></tr>
</tbody>
<tbody style="border-bottom:1px solid var(--line)">
<tr>
<th scope="rowgroup" rowspan="2" style="padding:.52em .32em;word-break:keep-all">OT, stronger cut</th>
<th scope="row" style="padding:.48em .32em;font-weight:500">CPU</th>
<td style="padding:.48em .32em;text-align:right">11.77 s<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:26.65%;background:#8b9f99"></span></span></td>
<td style="text-align:right;padding:.48em .32em">41 / 50</td></tr>
<tr>
<th scope="row" style="padding:.48em .32em;font-weight:500">GPU</th>
<td style="padding:.48em .32em;text-align:right">6.34 s<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:14.35%;background:var(--green)"></span></span></td>
<td style="text-align:right;padding:.48em .32em">47 / 50</td></tr>
</tbody>
</table>
<figcaption style="margin-top:.8em;color:var(--muted);font-size:.83em;line-height:1.58">Times include any exact LP solve. Each instance contributes its mean time per candidate. The tests used a Xeon Silver 4114 and a Tesla V100. The GPU LP solver used PDHG followed by crossover and simplex cleanup.</figcaption>
</figure>

Across [50 hub instances](https://arxiv.org/pdf/2612.32874#page=28), strengthening the cuts reduced the share of evaluations requiring an exact LP solve from 81–88% to 13–22% across problem sizes. That explains the drop from 38.99 to 6.34 seconds on the same GPU. To see the effect of GPU execution, compare the two rows with strengthened cuts. Moving the OT computation from CPU to GPU reduced mean evaluation time from 11.77 to 6.34 seconds per candidate.

How much time did the LP take to begin with? In the [capacitated p-median experiments](https://arxiv.org/pdf/2612.32874#page=58), classical Benders spent 30.0% of its time on subproblem LPs with 1,000 candidate sites and 97.9% with 8,000.

On the [ten hub instances with eight million routes](https://arxiv.org/pdf/2612.32874#page=59), that share was 99.9%. Even with stronger cuts and GPU acceleration, exact LP solves for the remaining candidates took 82.4% of total run time.

One comparison is missing. [Classical Benders and the GPU PDHG baseline](https://arxiv.org/pdf/2612.32874#page=25) solved every subproblem to optimality. How much would a general LP solver save if it too stopped once the bound exceeded the master’s estimate? That baseline would help isolate the extra benefit of exploiting the OT structure.

<!-- ko -->

[Fang 등](https://arxiv.org/abs/2612.32874)의 허브 입지 실험에서 GPU로 허브 조합 하나를 평가하는 데 평균 38.99초가 걸렸다. 같은 GPU에 Benders 컷을 강화하는 계산까지 맡기자 6.34초로 줄었다. 계산을 더 했는데 왜 빨라졌을까?

## 일반 선형계획 문제도 끝까지 풀 필요가 있을까?

마스터 문제가 설계안 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover></mrow></math>와 예상 운영비 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math>를 내놓았다고 하자. 설계에 따라 우변만 달라지는 하위 선형계획 문제(LP)를 생각해 보자. 허용하는 모든 설계에서 운영이 가능하고 최소 운영비가 유한하다고 하자.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>Q</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><msub><mo>min</mo><mrow><mi>y</mi><mo>≥</mo><mn>0</mn></mrow></msub><mo stretchy="false">{</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>y</mi><mo>∣</mo><mi>A</mi><mi>y</mi><mo>=</mo><mi>b</mi><mo>−</mo><mi>B</mi><mi>x</mi><mo stretchy="false">}</mo></mrow></math></div>
</div>

쌍대 제약 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msup><mi>A</mi><mo>⊤</mo></msup><mi>π</mi><mo>≤</mo><mi>c</mi></mrow></math>를 만족하는 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>π</mi></mrow></math>를 하나 구하면 모든 설계에서 최소 운영비의 하한을 얻는다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">(</mo><mi>b</mi><mo>−</mo><mi>B</mi><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>π</mi><mo>≤</mo><mi>Q</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

이때 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>η</mi><mo>≥</mo><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math>는 [유효한 Benders 컷](https://arxiv.org/pdf/2612.32874#page=7)이다. 마스터가 운영비를 100으로 잡았을 때 하한이 70이라면 이 컷을 추가해도 현재 후보는 그대로 남는다. 하한을 110까지 올리면 최소 운영비를 정확히 몰라도 100으로는 부족하다고 결론 내릴 수 있다.

하한이 추정값을 넘으면 그 후보에 대한 LP 풀이를 멈추고 컷을 추가해도 된다. [Zakeri 등(2000)](https://doi.org/10.1137/S1052623497318700)이 연구한 조기 종료다. 그렇다면 최적수송(optimal transport, OT) 문제에서는 **마스터의 추정값을 넘어설 만큼 높은 하한**을 어떻게 빨리 구할 수 있을까?

## 쌍대변수 두 개를 동시에 올리면

쌍대 제약 하나가 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>π</mi><mn>1</mn></msub><mo>+</mo><msub><mi>π</mi><mn>2</mn></msub><mo>≤</mo><mn>10</mn></mrow></math>이고 두 변수가 모두 4라고 하자. 한쪽을 4로 고정하면 다른 쪽은 6까지 올릴 수 있다. GPU에서 둘을 동시에 6으로 바꾸면 합이 12가 돼 제약을 위반한다.

공급량과 수요량을 맞추면서 총수송비를 최소화하는 OT 문제를 보자. 출발지 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>i</mi></mrow></math>에서 도착지 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>j</mi></mrow></math>로 한 단위를 보내는 비용을 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>라 하면 쌍대 제약은 비슷해 보인다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>+</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo>≤</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mspace width="2em" /><mo>∀</mo><mi>i</mi><mo>,</mo><mi>j</mi></mrow></math></div>
</div>

여기서도 양쪽을 동시에 올리면 같은 문제가 생긴다. 그런데 **출발지 두 곳의 쌍대변수가 한 제약식에 함께 들어가는 일은 없다.** 도착지 쪽 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi></mrow></math>를 고정하면 출발지마다 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math>를 어디까지 올릴 수 있는지 따로 계산할 수 있다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>←</mo><msub><mo>min</mo><mi>j</mi></msub><mo stretchy="false">(</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>−</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo stretchy="false">)</mo></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>ψ</mi><mi>j</mi></msub><mo>←</mo><msub><mo>min</mo><mi>i</mi></msub><mo stretchy="false">(</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>−</mo><msub><mi>φ</mi><mi>i</mi></msub><mo stretchy="false">)</mo></mrow></math></div>
</div>

첫 식은 각 행에서 가장 작은 감소비용(reduced cost)만큼 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math>를 올린다. GPU로 행별 최솟값을 동시에 구하고, 새 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>φ</mi></mrow></math>를 써서 열별 최솟값을 동시에 구한다. [이 두 번의 계산](https://arxiv.org/pdf/2612.32874#page=16)으로 쌍대 제약을 지키면서 컷을 강화할 수 있다. 일반 LP에서는 변수를 이렇게 두 묶음으로 나눌 수 있다는 보장이 없다.

공급량 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow></math>와 수요량 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow></math>가 모두 양수라고 하자. 쌍대변수를 올리면 왜 컷이 강해지는지는 수송비 하한을 보면 알 수 있다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mi>a</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>φ</mi><mo>+</mo><mi>b</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>ψ</mi></mrow></math></div>
</div>

어떤 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi></mrow></math>에서 시작해도 첫 식만 계산하면 모든 쌍대 제약을 만족한다. 두 식을 다 계산해도 쌍대 최적해에 도달한다는 보장은 없다. 가령 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi><mo>=</mo><mn>0</mn></mrow></math>에서 첫 식으로 구한 하한은 출발지마다 가장 싼 도착지로 전량을 보낼 때의 비용이다. 그곳에 수요가 얼마나 있는지는 전혀 반영되지 않는다.

## 최솟값만 구하면 되는데 왜 Sinkhorn 반복을 할까?

저자들은 공급과 수요를 번갈아 맞추면서 얻은 쌍대변수에서 출발한다. 총수송량을 1로 두고 경로별 수송량을 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>로 쓰자. 수송비에서 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math>를 뺀 값을 최소화한다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math>는 수송량 분포의 엔트로피다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mo>&#x0003E;</mo><mn>0</mn></mrow></math>이면 최적해는 다음 꼴이다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msub><mi>r</mi><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub><mo>,</mo><mspace width="2em" /><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msup><mi>e</mi><mrow><mo>−</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>/</mo><mi>ε</mi></mrow></msup></mrow></math></div>
</div>

[Sinkhorn 알고리즘](https://arxiv.org/pdf/2612.32874#page=12)은 행의 합이 공급량과 같아지도록 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math>을 구하고, 열의 합이 수요량과 같아지도록 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math>를 구한다. 열의 합을 맞추면 행의 합이 다시 틀어질 수 있어 두 계산을 반복한다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>r</mi><mi>i</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>j</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub></mrow></mfrac></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>s</mi><mi>j</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>r</mi><mi>i</mi></msub></mrow></mfrac></mrow></math></div>
</div>

이번에는 행과 열의 합을 구한다. 각 행은 같은 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math>를 읽고 자기 행의 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>r</mi><mi>i</mi></msub></mrow></math>만 바꾼다. GPU는 여러 행을 동시에 처리하고 한 행의 곱셈과 덧셈도 여러 스레드에 나눠 준다.

행의 합을 한 번 맞추고 멈춰 보자. 수요를 아직 못 맞췄어도 전체 합이 1이므로 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><mn>1</mn></mrow></math>이다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>r</mi><mi>i</mi></msub></mrow></math>, <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>s</mi><mi>j</mi></msub></mrow></math>로 놓고 수송량 식의 양변에 로그를 취하면 다음 부등식을 얻는다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>+</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>+</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math></div>
</div>

수송계획은 아직 수요를 못 맞췄어도 **배율에서 얻은 쌍대변수는 원래 LP의 쌍대 제약을 이미 만족한다.**

다만 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi></mrow></math>을 고정하면 이 하한은 [엔트로피를 반영한 최적값](https://arxiv.org/pdf/2612.32874#page=14) <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub></mrow></math>까지만 올라간다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≤</mo><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover><mo>&#x0003C;</mo><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math>이면 반복을 아무리 빨리 해도 이 하한으로는 현재 후보를 걸러낼 수 없다.

이때 행마다 합 대신 최솟값을 구해 컷을 강화하면 얼마나 더 올라갈까? 방금 행의 합을 맞췄으므로 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>a</mi><mi>i</mi></msub></mrow></math>다. 각 경로의 감소비용 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>가 적어도 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub></mrow></math>이므로 [하한의 증가량](https://arxiv.org/pdf/2612.32874#page=17)은 다음 부등식을 만족한다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>Δ</mi><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≥</mo><mo>−</mo><mi>ε</mi><munder><mo>∑</mo><mi>i</mi></munder><msub><mi>a</mi><mi>i</mi></msub><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>a</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

쌍대변수를 올리는 동안 경로별 수송량은 하나도 바뀌지 않았다. 그래도 하한이 마스터의 추정값을 넘으면 CPU에서 풀어야 했던 LP 하나를 건너뛸 수 있다.

## 시나리오가 하나여도 병렬화할 수 있는 이유

확률계획에서는 시나리오별로 하위 문제를 동시에 풀 수 있다. 허브 입지 실험에서는 후보마다 수송 LP가 하나다. 그 안에 출발지 200곳, 허브 50곳, 도착지 800곳을 잇는 경로가 800만 개나 된다.

같은 허브를 거치는 경로들은 용량을 나눠 쓴다. 출발지별로 공급량을 맞추고 도착지별로 수요량을 맞춘 뒤, 허브별 통과 물량을 동시에 합산할 수 있다. Bregman–Dykstra 알고리즘은 허브마다 직전에 곱한 배율을 되돌리고 용량을 넘을 때만 물량을 줄인다. 이때는 전체 합이 1이라는 보장이 없어 [쌍대변수를 보정한 뒤](https://arxiv.org/pdf/2612.32874#page=21) 컷을 만든다.

[CPU가 다음 후보를 보내도](https://arxiv.org/pdf/2612.32874#page=10) 경로별 단가는 같아 GPU에 둔 배열을 재사용한다. [허브 개설 여부](https://arxiv.org/pdf/2612.32874#page=54)에 따른 컷을 검사하는 데는 계수 50개와 상수항 하나면 된다.

[이 방식](https://arxiv.org/pdf/2612.32874#page=18)을 그대로 쓰려면 설계가 주어졌을 때 등식 제약으로 총배정량이 양수로 정해져야 한다. 각 제약식에 들어가는 변수들의 계수는 모두 같은 양수여야 하고 동시에 처리할 제약식끼리 변수를 공유하지 않아야 한다. 설비별 처리 물량에 상한을 두면 이런 구조가 나온다. 가동 시간에 상한을 두고 [제품마다 가공 시간이 다르면](https://arxiv.org/pdf/2612.32874#page=52) 계수가 달라져 같은 배율을 쓰기 어렵다.

## GPU가 줄인 시간과 컷이 줄인 시간

모든 제약을 만족하면서 비용이 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math> 이하인 수송계획을 찾으면 [현재 후보를 잘라낼 컷이 없다고 판정할 수도 있다](https://arxiv.org/pdf/2612.32874#page=9). [실험](https://arxiv.org/pdf/2612.32874#page=56)에서는 이 판정을 생략하고 OT 컷으로 후보를 걸러내지 못할 때마다 CPU에서 원래 LP를 최적해까지 풀었다.

<figure style="margin:1.5em 0;line-height:1.45">
<table style="border-collapse:collapse;width:100%;table-layout:fixed;font-size:clamp(12px,2.6vw,15px);text-align:left;font-variant-numeric:tabular-nums">
<caption style="font-size:1.06em;font-weight:650;text-align:left;padding-bottom:.7em">허브 입지 문제 50개에서 하위 문제를 평가한 결과</caption>
<colgroup><col style="width:27%"><col style="width:17%"><col style="width:34%"><col style="width:22%"></colgroup>
<thead style="background:var(--green-soft);color:var(--green)"><tr>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:left">평가 방식</th>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:left">장치</th>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:right">후보당 시간</th>
<th scope="col" style="padding:.48em .32em;word-break:keep-all;text-align:right">1시간 내 해결</th>
</tr></thead>
<tbody style="border-bottom:1px solid var(--line)">
<tr>
<th scope="rowgroup" rowspan="2" style="padding:.52em .32em;word-break:keep-all">매번 LP 풀이</th>
<th scope="row" style="padding:.48em .32em;font-weight:500">CPU</th>
<td style="padding:.48em .32em;text-align:right">44.17초<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:100.0%;background:#8b9f99"></span></span></td>
<td style="text-align:right;padding:.48em .32em">32 / 50</td></tr>
<tr>
<th scope="row" style="padding:.48em .32em;font-weight:500">GPU</th>
<td style="padding:.48em .32em;text-align:right">26.39초<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:59.75%;background:var(--green)"></span></span></td>
<td style="text-align:right;padding:.48em .32em">37 / 50</td></tr>
</tbody>
<tbody style="border-bottom:1px solid var(--line)">
<tr>
<th scope="rowgroup" rowspan="2" style="padding:.52em .32em;word-break:keep-all">OT 기본 컷</th>
<th scope="row" style="padding:.48em .32em;font-weight:500">CPU</th>
<td style="padding:.48em .32em;text-align:right">43.76초<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:99.07%;background:#8b9f99"></span></span></td>
<td style="text-align:right;padding:.48em .32em">28 / 50</td></tr>
<tr>
<th scope="row" style="padding:.48em .32em;font-weight:500">GPU</th>
<td style="padding:.48em .32em;text-align:right">38.99초<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:88.27%;background:var(--green)"></span></span></td>
<td style="text-align:right;padding:.48em .32em">30 / 50</td></tr>
</tbody>
<tbody style="border-bottom:1px solid var(--line)">
<tr>
<th scope="rowgroup" rowspan="2" style="padding:.52em .32em;word-break:keep-all">OT 컷 강화</th>
<th scope="row" style="padding:.48em .32em;font-weight:500">CPU</th>
<td style="padding:.48em .32em;text-align:right">11.77초<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:26.65%;background:#8b9f99"></span></span></td>
<td style="text-align:right;padding:.48em .32em">41 / 50</td></tr>
<tr>
<th scope="row" style="padding:.48em .32em;font-weight:500">GPU</th>
<td style="padding:.48em .32em;text-align:right">6.34초<span aria-hidden="true" style="display:block;background:var(--green-soft);margin-top:.22em;height:.31em"><span style="display:block;height:100%;width:14.35%;background:var(--green)"></span></span></td>
<td style="text-align:right;padding:.48em .32em">47 / 50</td></tr>
</tbody>
</table>
<figcaption style="margin-top:.8em;color:var(--muted);font-size:.83em;line-height:1.58">원래 LP를 푼 시간까지 포함해 문제마다 후보당 평균을 구한 뒤 50개 평균을 냈다. CPU는 Xeon Silver 4114, GPU는 Tesla V100을 썼다. GPU로 LP 최적해를 구할 때는 PDHG 이후 crossover와 simplex까지 실행했다.</figcaption>
</figure>

[허브 입지 문제 50개](https://arxiv.org/pdf/2612.32874#page=28)에서 컷을 강화하자 원래 LP까지 푼 비율이 문제 크기별로 81~88%에서 13~22%로 떨어졌다. 같은 GPU에서 38.99초가 6.34초로 줄어든 이유다. 컷을 강화한 두 행끼리 비교하면 OT 계산을 CPU에서 GPU로 옮긴 효과도 보인다. 후보당 평균 11.77초에서 6.34초로 줄었다.

하위 LP가 원래 얼마나 오래 걸렸는지도 봐야 한다. [용량 제약이 있는 p-median 문제](https://arxiv.org/pdf/2612.32874#page=58)에서 기존 Benders 분해가 하위 LP에 쓴 시간은 입지 후보가 1,000곳일 때 전체의 30.0%, 8,000곳일 때 97.9%였다.

[경로가 800만 개인 허브 문제 10개](https://arxiv.org/pdf/2612.32874#page=59)에서는 기존 Benders 분해가 전체 시간의 99.9%를 하위 LP에 썼다. 컷을 강화하고 GPU를 써도 전체 시간의 82.4%는 걸러내지 못한 후보의 LP를 푸는 데 들었다.

한 가지 비교가 아쉽다. [기존 Benders와 GPU PDHG](https://arxiv.org/pdf/2612.32874#page=25)는 매번 하위 LP를 최적해까지 풀었다. 범용 LP 솔버도 하한이 마스터의 추정값을 넘을 때 멈추게 했다면, 조기 종료만으로 아낀 시간과 OT 구조를 활용해 더 아낀 시간을 구분하기 쉬웠을 것이다.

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
excerpt: "With only one scenario, what can a GPU compute in parallel in Benders decomposition? How can we tell that the master has underestimated shipping costs before we have even met demand?"
excerpt_ko: "시나리오가 하나뿐인 Benders 분해에서 GPU는 무엇을 병렬로 계산할까? 아직 수요도 다 맞추지 못했는데 마스터가 예상한 수송비로는 부족하다는 걸 어떻게 알 수 있을까?"
language: "en-ko"
has_korean_note: false
---

In the hub location experiments of [Fang et al.](https://arxiv.org/abs/2612.32874), evaluating a candidate took 38.99 seconds on average with a GPU. Adding a step on the same GPU to strengthen the Benders cut brought that down to 6.34 seconds. Why did doing more work save time?

A GPU can accelerate the matrix operations in optimal transport (OT) even outside Benders decomposition. In Benders, the intermediate results can **prove that even the cheapest shipment plan costs more than the master estimated**. When that happens, the CPU can skip solving the original linear program (LP) to optimality.

## How much work does it take to prove the budget is too low?

Suppose the master chooses a set of hubs <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover></mrow></math> and budgets <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math> for shipping. To find the cheapest transport plan for these hubs, we must match supply and demand and show that the plan achieves the minimum cost <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math>.

For now, it suffices to show that no plan fits the budget. Finding one expensive plan tells us little. A cheaper one might exist. A feasible solution of the original LP dual gives an affine bound <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>≤</mo><mi>Q</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math> for every choice of hubs. Suppose this bound already exceeds the budget.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover><mo>&#x0003C;</mo><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≤</mo><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math></div>
</div>

We can add <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>η</mi><mo>≥</mo><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math> to the master without knowing the exact minimum cost. If the master proposes the same hubs again, it must budget at least <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math> for shipping.

## What can run in parallel with just one scenario?

In stochastic programming, fixing the design lets us solve scenario subproblems in parallel. In the hub experiments each candidate has just one transport LP. That single LP has up to eight million routes linking origins to destinations through hubs.

First consider direct shipments from origins to destinations. Normalize the total flow to one. A shipment from origin <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>i</mi></mrow></math> to destination <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>j</mi></mrow></math> has size <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math> and unit cost <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>. Assume positive supplies <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow></math> and demands <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow></math>.

The authors subtract <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math> from the transport cost, where <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math> is the entropy of the transport plan. For <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mo>&#x0003E;</mo><mn>0</mn></mrow></math>, the minimizer takes a simple form.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msub><mi>r</mi><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub><mo>,</mo><mspace width="2em" /><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msup><mi>e</mi><mrow><mo>−</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>/</mo><mi>ε</mi></mrow></msup></mrow></math></div>
</div>

Cheaper routes have larger entries <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>. [Sinkhorn scaling](https://arxiv.org/pdf/2612.32874#page=12) fixes the column factors <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math> and computes row factors <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math> to match supplies. It then fixes <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math> and updates <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math> to match demands. The column update can disturb the row sums, so we alternate the two steps.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>r</mi><mi>i</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>j</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub></mrow></mfrac></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>s</mi><mi>j</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>r</mi><mi>i</mi></msub></mrow></mfrac></mrow></math></div>
</div>

Every row reads the same vector <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math> and writes only its own <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>r</mi><mi>i</mi></msub></mrow></math>. The GPU can process many rows at once and split the products and sums within each row across threads. The column updates have to wait for the new <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math>.

When the [CPU solves the master](https://arxiv.org/pdf/2612.32874#page=10) and sends over a new candidate, the route costs stay the same. The GPU reuses the cost and work arrays. Only supplies, demands and capacities change. Even in the eight-million-route case, the [design decisions](https://arxiv.org/pdf/2612.32874#page=54) are which of 50 hubs to open. To check for a violated cut, the CPU needs just 50 coefficients and a constant from the GPU.

## Strengthening the cut without changing the flows

Suppose we stop just after matching the row sums. How can we bound the minimum cost when we have yet to meet demand at each destination?

The row sums add up to one, so no entry <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math> exceeds one. Set <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>r</mi><mi>i</mi></msub></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>s</mi><mi>j</mi></msub></mrow></math>. Taking logs of <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math> and rearranging gives the dual constraints of the original transport LP.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>+</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>+</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math></div>
</div>

Pick any plan that meets both supply and demand. Multiply each inequality by that plan’s flow on the corresponding route and sum over all routes. The right side is the cost of the plan. The left side is the same for every such plan because the row and column sums are fixed.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mi>a</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>φ</mi><mo>+</mo><mi>b</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>ψ</mi></mrow></math></div>
</div>

Only unit costs enter the dual constraints. The same dual variables therefore give a bound even as supplies and demands change with the design.

How high can the bound go? At fixed <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi></mrow></math>, the Sinkhorn bound converges to the [optimal value of the regularized problem](https://arxiv.org/pdf/2612.32874#page=14) <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub></mrow></math>. If <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≤</mo><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover><mo>&#x0003C;</mo><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math>, this bound can never rule out the candidate, however fast the GPU runs.

How far can we raise <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math> if we hold <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi></mrow></math> fixed? The dual constraint must hold for every <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>j</mi></mrow></math>, so the tightest route sets the limit.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>←</mo><msub><mo>min</mo><mi>j</mi></msub><mo stretchy="false">(</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>−</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo stretchy="false">)</mo></mrow></math></div>
</div>

This raises <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math> by the smallest reduced cost in its row. Use the new <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>φ</mi></mrow></math> to repeat the calculation along the columns. To [strengthen the cut](https://arxiv.org/pdf/2612.32874#page=16), the GPU takes minima along the same dimensions it just summed over.

Immediately after a row update, <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>a</mi><mi>i</mi></msub></mrow></math>. The reduced cost <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math> on each route is therefore at least <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub></mrow></math>. Weighting the increases by supply gives a [lower bound on the gain](https://arxiv.org/pdf/2612.32874#page=17).

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>Δ</mi><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≥</mo><mo>−</mo><mi>ε</mi><munder><mo>∑</mo><mi>i</mi></munder><msub><mi>a</mi><mi>i</mi></msub><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>a</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

**The flow on every route stayed exactly the same** as we raised the dual variables. If the new bound exceeds the master’s estimate, we can add the cut and move on to the next candidate. Computing row and column minima on the GPU has just saved an LP solve on the CPU.

## Which subproblems have this structure?

In the [LP subproblems studied here](https://arxiv.org/pdf/2612.32874#page=7), the unit costs and constraint matrix are fixed. The right-hand sides are affine in the design variables. Every design the master allows must admit a feasible operating plan with a finite optimum. Once the design is fixed, the equalities must determine a positive total allocation.

Other LP subproblems can also yield a cut before optimality if we can get a dual feasible solution early. The GPU scaling step also needs [blocks of constraints](https://arxiv.org/pdf/2612.32874#page=18) that play the role of rows and columns. When every variable in a constraint has the same positive coefficient, the sum of the variables determines the scaling factor. Constraints in the same block can be processed in parallel if they share no variables.

Routes through the same hub share its capacity. After matching supplies by origin and demands by destination, we can sum flows through all hubs in parallel. At each hub, the Bregman–Dykstra iteration undoes the previous scaling and scales down only if the flow exceeds capacity. Total flow can now differ from one, so the authors [adjust the dual variables](https://arxiv.org/pdf/2612.32874#page=21) before forming a cut.

Allocating product orders to machines has the same structure when each machine has a limit on total output. What if the limit is on machine hours? If processing times differ by product, the coefficients differ too. The same scaling rule no longer applies directly. [Flow conservation with opposite signs for inflows and outflows](https://arxiv.org/pdf/2612.32874#page=52) poses a similar problem.

## How much time did stronger cuts and the GPU each save?

A feasible plan costing at most <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math> would [certify that no cut is violated](https://arxiv.org/pdf/2612.32874#page=9). The [experiments](https://arxiv.org/pdf/2612.32874#page=56) skipped this test. Whenever the OT cut failed to rule out the candidate, the CPU solved the original LP to optimality.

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

In the [50 hub instances](https://arxiv.org/pdf/2612.32874#page=28), the share of candidates requiring an exact LP solve ranged from 81% to 88% across problem sizes. Strengthening the cuts brought that share down to 13–22%. That explains how mean evaluation time fell from 38.99 to 6.34 seconds on the same GPU.

To see the effect of GPU execution, compare the two rows with strengthened cuts. Moving the OT calculation from CPU to GPU reduced mean evaluation time from 11.77 to 6.34 seconds per candidate.

How much time did the LP take to begin with? In the [capacitated p-median experiments](https://arxiv.org/pdf/2612.32874#page=58), classical Benders spent 30.0% of its time solving subproblem LPs with 1,000 candidate sites and 97.9% with 8,000.

In the [ten hub instances with eight million routes](https://arxiv.org/pdf/2612.32874#page=59), that share was 99.9%. Even with GPU acceleration and stronger cuts, exact LP solves for the remaining candidates took 82.4% of total run time. Doubling the speed of the row sums would leave that part of the computation untouched.

<!-- ko -->

[Fang 등](https://arxiv.org/abs/2612.32874)의 허브 입지 실험에서 GPU를 썼을 때 후보 하나를 평가하는 데 평균 38.99초가 걸렸다. 같은 GPU에서 Benders 컷을 강화하는 계산을 추가하자 6.34초로 줄었다. 계산을 더 했는데 왜 빨라졌을까?

최적수송(optimal transport, OT) 문제의 행렬 연산은 Benders 분해 없이도 GPU로 가속할 수 있다. Benders 분해에서는 수송량을 조정하는 도중에 얻은 값으로 **아무리 싸게 보내도 마스터가 예상한 수송비를 넘는다는 사실**을 증명할 수 있다. 이때는 CPU에서 원래 선형계획 문제(LP)를 끝까지 풀 필요가 없다.

## 예산이 부족하다는 걸 보이려면 어디까지 풀어야 할까?

마스터 문제가 고른 허브 조합을 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover></mrow></math>, 이때 예상한 수송비를 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math>라고 하자. 이 조합에서 가장 싼 수송계획을 찾으려면 공급과 수요를 모두 맞추고, 그 계획의 비용이 최소 수송비 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math>와 같다는 것까지 보여야 한다.

지금은 이 예산으로 보낼 방법이 없다는 것만 보여도 된다. 예산을 초과한 수송계획 하나를 찾아서는 이 결론을 내릴 수 없다. 더 싼 계획이 있을 수 있기 때문이다. 원래 LP의 쌍대 제약을 만족하는 해를 구하면 모든 허브 조합에서 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>≤</mo><mi>Q</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math>인 일차식을 얻는다. 이 하한이 이미 예상 수송비를 넘었다고 하자.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover><mo>&#x0003C;</mo><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≤</mo><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math></div>
</div>

최소 수송비가 정확히 얼마인지는 몰라도 마스터 문제에 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>η</mi><mo>≥</mo><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo></mrow></math>를 추가할 수 있다. 같은 허브 조합을 다시 내놓으려면 적어도 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math>만큼은 수송비로 잡아야 한다.

## 시나리오가 하나라면 무엇을 병렬화할까?

확률계획에서는 설계를 고정한 뒤 시나리오별 하위 문제를 동시에 풀 수 있다. 이 논문의 허브 입지 실험에서는 후보마다 수송 LP가 하나다. 그 안에 출발지와 허브, 도착지를 잇는 경로가 많게는 800만 개나 된다.

우선 허브를 거치지 않고 출발지에서 도착지로 바로 보내는 경우를 보자. 총수송량을 1로 두고, 출발지 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>i</mi></mrow></math>에서 도착지 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>j</mi></mrow></math>로 보내는 양을 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>, 단위 수송비를 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>라고 쓰자. 공급량 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow></math>와 수요량 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow></math>는 모두 양수라고 하자.

저자들은 수송비에서 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math>를 뺀 값을 최소화한다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>H</mi><mo stretchy="false">(</mo><mi>P</mi><mo stretchy="false">)</mo></mrow></math>는 수송량 분포의 엔트로피다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi><mo>&#x0003E;</mo><mn>0</mn></mrow></math>이면 최적해를 다음과 같이 쓸 수 있다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msub><mi>r</mi><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub><mo>,</mo><mspace width="2em" /><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msup><mi>e</mi><mrow><mo>−</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>/</mo><mi>ε</mi></mrow></msup></mrow></math></div>
</div>

수송비가 쌀수록 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>는 크다. [Sinkhorn 알고리즘](https://arxiv.org/pdf/2612.32874#page=12)은 열의 배율 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math>를 고정하고 공급량에 맞춰 행의 배율 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math>을 구한다. 이번에는 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math>을 고정하고 수요량에 맞춰 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math>를 구한다. 열의 합을 맞추는 동안 행의 합이 다시 틀어질 수 있어 두 계산을 반복한다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>r</mi><mi>i</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>a</mi><mi>i</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>j</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>s</mi><mi>j</mi></msub></mrow></mfrac></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>s</mi><mi>j</mi></msub><mo>←</mo><mfrac><mrow><msub><mi>b</mi><mi>j</mi></msub></mrow><mrow><msub><mo>∑</mo><mi>i</mi></msub><msub><mi>K</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><msub><mi>r</mi><mi>i</mi></msub></mrow></mfrac></mrow></math></div>
</div>

첫 식을 보면 모든 행이 같은 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>s</mi></mrow></math>를 읽고 자기 행의 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>r</mi><mi>i</mi></msub></mrow></math>만 바꾼다. GPU는 여러 행을 동시에 처리하고, 한 행 안의 곱셈과 덧셈도 여러 스레드에 나눠 준다. 다음에 계산할 열들은 새 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>r</mi></mrow></math>이 나올 때까지 기다려야 한다.

[CPU가 마스터 문제를 풀어](https://arxiv.org/pdf/2612.32874#page=10) 다음 후보를 보내도 경로별 단가는 그대로다. 비용과 작업용 배열은 GPU에 둔 채 공급량과 수요량, 용량만 바꿔 쓴다. 경로가 800만 개인 문제에서도 [마스터가 결정할 변수](https://arxiv.org/pdf/2612.32874#page=54)는 허브 50곳의 개설 여부다. CPU가 컷 위반 여부를 확인하는 데는 GPU에서 하한을 나타내는 계수 50개와 상수항 하나만 받아 오면 된다.

## 수송량을 그대로 두고 컷을 강화하는 법

행의 합만 맞추고 멈췄다고 하자. 아직 도착지별 수요도 못 맞췄는데 어떻게 최소 수송비의 하한을 알 수 있을까?

행의 합을 모두 더하면 1이므로 각 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>는 1 이하다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>r</mi><mi>i</mi></msub></mrow></math>, <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><mi>ε</mi><mi>log</mi><msub><mi>s</mi><mi>j</mi></msub></mrow></math>로 놓고 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>에 로그를 취해 정리하면 원래 수송 문제의 쌍대 제약이 나온다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>+</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo>=</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>+</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math></div>
</div>

이제 공급과 수요를 모두 맞춘 수송계획을 아무거나 하나 고르자. 위 부등식의 양변에 그 계획의 경로별 수송량을 곱해 더하면 오른쪽은 총수송비다. 왼쪽은 행과 열의 합이 정해져 있으므로 어느 계획을 골라도 같다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>ℓ</mi><mo stretchy="false">(</mo><mi>x</mi><mo stretchy="false">)</mo><mo>=</mo><mi>a</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>φ</mi><mo>+</mo><mi>b</mi><mo stretchy="false">(</mo><mi>x</mi><msup><mo stretchy="false">)</mo><mo>⊤</mo></msup><mi>ψ</mi></mrow></math></div>
</div>

쌍대 제약에는 수송 단가만 들어간다. 따라서 설계에 따라 공급량과 수요량이 달라져도 같은 쌍대변수로 하한을 계산할 수 있다.

문제는 하한이 얼마나 높으냐다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ε</mi></mrow></math>을 고정하고 Sinkhorn 반복을 계속하면 하한은 [엔트로피를 반영한 문제의 최적값](https://arxiv.org/pdf/2612.32874#page=14) <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub></mrow></math>에 수렴한다. <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>Q</mi><mi>ε</mi></msub><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≤</mo><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover><mo>&#x0003C;</mo><mi>Q</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo></mrow></math>인 후보는 GPU가 아무리 빨리 반복해도 이 하한으로는 걸러낼 수 없다.

그럼 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>ψ</mi></mrow></math>를 그대로 두고 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math>를 얼마나 더 올릴 수 있을까? 쌍대 제약을 모든 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>j</mi></mrow></math>에서 만족해야 하므로 가장 여유가 적은 경로 하나가 한도를 정한다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>φ</mi><mi>i</mi></msub><mo>←</mo><msub><mo>min</mo><mi>j</mi></msub><mo stretchy="false">(</mo><msub><mi>C</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>−</mo><msub><mi>ψ</mi><mi>j</mi></msub><mo stretchy="false">)</mo></mrow></math></div>
</div>

각 행에서 가장 작은 감소비용(reduced cost)만큼 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>φ</mi><mi>i</mi></msub></mrow></math>를 올린 셈이다. 바뀐 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mi>φ</mi></mrow></math>로 열마다 같은 계산을 한다. [이렇게 컷을 강화할 때도](https://arxiv.org/pdf/2612.32874#page=16) GPU는 앞에서 합을 구하던 방향으로 최솟값을 구하면 된다.

방금 행의 합을 맞췄다면 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>≤</mo><msub><mi>a</mi><mi>i</mi></msub></mrow></math>이므로 각 경로의 감소비용 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>P</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math>는 적어도 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mo>−</mo><mi>ε</mi><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub></mrow></math>다. 행별로 올린 값에 공급량을 곱해 더하면 하한이 [적어도 얼마나 올라가는지](https://arxiv.org/pdf/2612.32874#page=17) 알 수 있다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>Δ</mi><mi>ℓ</mi><mo stretchy="false">(</mo><mover accent="true"><mrow><mi>x</mi></mrow><mo>^</mo></mover><mo stretchy="false">)</mo><mo>≥</mo><mo>−</mo><mi>ε</mi><munder><mo>∑</mo><mi>i</mi></munder><msub><mi>a</mi><mi>i</mi></msub><mi>log</mi><msub><mi>a</mi><mi>i</mi></msub><mo>=</mo><mi>ε</mi><mi>H</mi><mo stretchy="false">(</mo><mi>a</mi><mo stretchy="false">)</mo></mrow></math></div>
</div>

쌍대변수를 올리는 동안 **경로별 수송량은 하나도 바뀌지 않았다.** 그래도 하한이 마스터의 추정값을 넘으면 컷을 추가하고 다음 후보로 넘어갈 수 있다. GPU로 행과 열의 최솟값을 구한 덕분에 CPU에서 풀어야 했던 LP 하나를 건너뛴 셈이다.

## 어떤 하위 문제에 쓸 수 있을까?

[논문에서 다루는 하위 LP](https://arxiv.org/pdf/2612.32874#page=7)는 단가와 제약행렬이 고정돼 있고 우변만 설계변수의 일차식으로 바뀐다. 마스터 문제가 허용하는 설계마다 운영이 가능하고 최적값이 유한해야 한다. 설계를 고정하면 등식 제약만으로 총배정량이 양수로 정해져야 한다.

쌍대 제약을 만족하는 해를 일찍 구할 수 있다면 다른 LP에서도 최적해를 구하기 전에 컷을 추가할 수 있다. 이 논문처럼 GPU로 배율을 구하려면 행과 열에 해당하는 [제약식 묶음](https://arxiv.org/pdf/2612.32874#page=18)도 필요하다. 한 제약식에 들어가는 변수들의 계수가 모두 같은 양수면 그 변수들의 합만 보고 배율을 정할 수 있다. 같은 묶음에 속한 제약식끼리 변수를 공유하지 않으면 한꺼번에 계산할 수 있다.

허브 입지 문제에서는 같은 허브를 거치는 경로끼리 용량을 나눠 쓴다. 출발지별로 공급량을 맞추고 도착지별로 수요량을 맞춘 다음, 허브별로 물량을 동시에 합산할 수 있다. Bregman–Dykstra 알고리즘은 허브마다 직전에 곱한 배율을 되돌리고 용량을 초과할 때만 물량을 줄인다. 이때는 총량이 1이라는 보장이 없어 [쌍대변수를 보정한 뒤](https://arxiv.org/pdf/2612.32874#page=21) 컷을 만든다.

제품별 주문량을 여러 설비에 배정할 때도 설비별 처리 물량에 상한이 있으면 같은 구조가 나온다. 설비 가동 시간에 상한을 두면 어떨까? 제품마다 단위당 가공 시간이 다르면 계수가 달라진다. [유입량과 유출량의 부호가 다른 유량 보존식](https://arxiv.org/pdf/2612.32874#page=52)과 마찬가지로 위 배율을 그대로 쓸 수 없다.

## GPU가 줄인 시간과 컷이 줄인 시간

모든 제약을 만족하면서 비용이 <math xmlns="http://www.w3.org/1998/Math/MathML"><mrow><mover accent="true"><mrow><mi>η</mi></mrow><mo>^</mo></mover></mrow></math> 이하인 수송계획을 찾으면 [현재 후보를 잘라낼 컷이 없다고 판정할 수도 있다](https://arxiv.org/pdf/2612.32874#page=9). [실험](https://arxiv.org/pdf/2612.32874#page=56)에서는 이 판정을 생략하고 OT로 만든 컷이 현재 후보를 걸러내지 못할 때마다 CPU에서 원래 LP를 최적해까지 풀었다.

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

[허브 입지 문제 50개](https://arxiv.org/pdf/2612.32874#page=28)에서 컷을 강화하기 전에는 원래 LP까지 풀어야 했던 후보의 비율이 문제 크기별로 81~88%였다. 컷을 강화하자 이 비율이 13~22%로 떨어졌다. 같은 GPU를 쓰면서도 38.99초가 6.34초로 줄어든 이유다.

GPU로 옮긴 효과를 보려면 컷을 강화한 두 행을 비교하면 된다. OT 계산을 CPU에서 GPU로 옮기자 후보당 평균 평가 시간이 11.77초에서 6.34초로 줄었다.

하위 LP가 원래 얼마나 오래 걸렸는지도 봐야 한다. [용량 제약이 있는 p-median 문제](https://arxiv.org/pdf/2612.32874#page=58)에서도 기존 Benders 분해가 하위 LP에 쓴 시간은 입지 후보가 1,000곳일 때 전체의 30.0%, 8,000곳일 때 97.9%였다.

경로가 800만 개인 [허브 입지 문제 10개](https://arxiv.org/pdf/2612.32874#page=59)에서는 그 비중이 99.9%였다. 컷을 강화하고 GPU로 가속한 뒤에도 전체 시간의 82.4%는 걸러내지 못한 후보의 LP를 푸는 데 들었다. GPU가 행의 합을 두 배 빨리 구해도 이 LP를 푸는 데 걸리는 시간은 줄지 않는다.

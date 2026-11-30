---
layout: post
title: "Keeping the N costliest scenarios in Benders decomposition"
title_ko: "비용 상위 N개를 기억하는 Benders 분해"
date: 2026-11-30
category: "stochastic-nonlinear-optimization"
category_label: "Mathematical Optimization"
research_group: "algorithmic_reviews"
research_category: "stochastic-nonlinear-optimization"
research_category_label: "Mathematical Optimization"
application_category: ""
application_category_label: ""
method_category: "stochastic-nonlinear-optimization"
method_category_label: "Mathematical Optimization"
paper_title: "A Robust Optimization Framework for Energy System Capacity Expansion under Line Outage Uncertainty"
authors: "Kamran Forghani, Lina Reichenberg, Fredrik Hedenus, Iegor Riepin"
venue: "arXiv preprint"
year: "2026"
doi: "10.48550/arXiv.2611.34113"
arxiv: "2611.34113"
source_url: "https://arxiv.org/pdf/2611.34113"
tags:
  - "capacity expansion"
  - "transmission outages"
  - "scenario sampling"
  - "robust optimization"
  - "Benders decomposition"
excerpt: "In a Benders decomposition for capacity expansion, each new plan faces fresh outage scenarios alongside the costliest ones from the previous iteration."
excerpt_ko: "전력 설비 투자안을 갱신할 때마다 새로 뽑은 고장 시나리오와 직전에 비용이 컸던 시나리오를 함께 평가한다."
language: "en-ko"
has_korean_note: false
---

Suppose we are deciding where to build capacity against transmission outages. The outage that costs one plan the most may be easy to handle once the next plan adds capacity in that region. What interested me in this paper was **how the authors decide which outages to carry forward each time the investment plan changes**.

## 100 fresh scenarios and up to 30 from the last round

At each iteration of their Benders decomposition, Forghani and colleagues fix the current investment plan and draw 100 new year-long histories of line failures and repairs. They add up to 30 scenarios that were costly in the previous iteration. **They solve the operating problem again for the retained scenarios under the current plan.** They then rank the combined set by the newly computed costs and keep the top 30 for the next iteration.

Suppose the latest investment pushes the previous round’s costliest outage out of the top 30. That outage drops off the list. The operating-cost lower bounds derived along the way remain in the investment problem as Benders cuts. Updating the list preserves the constraints learned from earlier solves.

## What can this sample establish?

Keeping costly scenarios overrepresents them in the combined sample, so their frequency there cannot tell us how often they occur. A rare outage that has never been drawn has no chance of entering the top 30. The authors evaluate the selected plan on 1,000 independently drawn scenarios. In the most severe case, the reported 0.94% gap compares a lower bound on the best achievable worst-case cost in the optimization sample with an estimated upper bound on the selected plan’s 99th percentile of cost in the independent sample. Those bounds concern different quantities, so the gap cannot certify how close the plan is to optimal.

<!-- ko -->

송전선 고장에 대비해 설비를 어디에 얼마나 지을지 정한다고 하자. 한 투자안에서 가장 큰 비용을 초래한 고장도 그 지역에 설비를 보강하면 다음 투자안에서는 별문제가 아닐 수 있다. 내가 이 논문에서 흥미롭게 본 대목은 **어떤 고장 시나리오를 다음 반복에 남길지, 투자안을 바꿀 때마다 다시 정한다는 점**이다.

## 새로 뽑은 100개와 지난번에 남긴 30개

Forghani와 동료들은 Benders 분해의 매 반복에서 현재 투자안을 고정하고 송전선의 1년치 고장·복구 시나리오를 100개 새로 뽑는다. 여기에 직전 반복에서 비용이 컸던 시나리오를 최대 30개 더한다. **저장해 둔 시나리오도 현재 투자안으로 운영 문제를 다시 푼다.** 이렇게 계산한 비용으로 전체 시나리오의 순위를 새로 매기고, 상위 30개를 다음 반복에 남긴다.

가령 지난번에 가장 비쌌던 고장이 이번 설비 보강으로 상위 30개 밖으로 밀려나면 그 시나리오는 목록에서 빠진다. 다만 그동안 각 운영 문제에서 구한 비용 하한은 Benders 컷으로 투자 문제에 남는다. 시나리오 목록을 갱신해도 이전 계산에서 얻은 제약은 계속 쓰는 셈이다.

## 이 표본으로 어디까지 말할 수 있나

비용이 큰 시나리오를 골라 남겼으니, 새 시나리오와 합친 표본에서 고비용 사례가 차지하는 비율을 실제 발생 확률로 읽을 수는 없다. 반대로 아직 한 번도 뽑히지 않은 드문 고장은 상위 30개에 들어올 기회조차 없다. 저자들은 최종 투자안을 별도로 뽑은 시나리오 1,000개에서 평가한다. 가장 가혹한 조건에서 보고한 0.94%는 최적화 표본의 최악 비용 하한과, 별도 표본으로 추정한 최종안의 비용 99백분위수 상한 사이의 격차다. 두 값이 서로 다른 대상을 재므로, 이 수치로 최적해와의 거리를 보장할 수는 없다.

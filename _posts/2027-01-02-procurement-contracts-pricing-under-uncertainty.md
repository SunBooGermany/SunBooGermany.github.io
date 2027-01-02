---
layout: post
title: "Optimizing Procurement Contracts and Product Prices under Market Uncertainty"
title_ko: "시장 불확실성을 고려한 원료 구매계약과 제품 판매가격 최적화"
date: 2027-01-02
category: stochastic-nonlinear-optimization
category_label: "Mathematical Optimization"
research_group: algorithmic_reviews
research_category: stochastic-nonlinear-optimization
research_category_label: "Mathematical Optimization"
application_category: ""
application_category_label: ""
method_category: "stochastic-nonlinear-optimization"
method_category_label: "Mathematical Optimization"
paper_title: "Optimal procurement contract selection with price optimization under uncertainty for process networks"
authors: "B. A. Calfa, I. E. Grossmann"
venue: "Computers & Chemical Engineering 82, 330–343"
year: "2015"
doi: "10.1016/j.compchemeng.2015.07.015"
arxiv: ""
source_url: "https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf"
tags:
  - "two-stage stochastic programming"
  - "process networks"
  - "procurement contracts"
  - "price optimization"
  - "outer approximation"
  - "mixed-integer nonlinear programming"
  - "value of the stochastic solution"
excerpt: "Buying raw materials in bulk lowers the unit cost, but selling the extra output may require a price cut. Calfa and Grossmann jointly optimize procurement contracts and sales plans to maximize expected profit under uncertain spot prices and product demand."
excerpt_ko: "원료를 많이 사면 단가가 내려가지만 늘어난 생산량을 팔려면 제품 가격도 낮춰야 한다. Calfa와 Grossmann은 원료 현물가격과 제품 수요가 불확실할 때 기대이익을 최대화하는 구매계약과 판매계획을 함께 구했다."
language: "en-ko"
has_korean_note: false
---

In the [first example](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=14), a plant converts raw material A into intermediate B. How it splits B between two downstream processes determines how much of products C and D it makes. [Only D can be stored, up to 6 tonnes](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=27). The value of a discount on A depends on how much C and D the plant can sell.

The authors formulate the six-month production plan as a [two-stage stochastic program](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=10). The firm chooses contracts, purchase commitments and monthly sales volumes for the entire horizon up front. Once market conditions are known, it decides how much extra A to buy on the spot market, how much to produce in each process and how much D to carry in inventory.

## How quantities affect purchase and selling prices

Under the [bulk discount contract](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=28), 39 tonnes of A cost $3.06 per tonne, or $119.34. At 40 tonnes, the price falls to $2.38 on the entire order. Buying one more tonne brings the bill down to $95.20, a saving of $24.14.

Another contract discounts [only the quantity above 20 tonnes](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=27). A [three-month contract](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=28) offers a lower price of $1.70 per tonne but requires at least 30 tonnes each month. [The formulation of Park et al. (2006)](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=24) handles even the discontinuous bulk discount with linear constraints. Each price bracket has its own purchase variable, and binary variables select a single bracket.

Given a sales volume <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math>, the [inverse demand function](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=9) gives the unit price <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo></mrow></math>. The material balance remains linear in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math>. The nonlinearity enters through revenue <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>R</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>S</mi></mrow></math>. If price falls as <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>a</mi><mo>−</mo><mi>b</mi><mi>S</mi></mrow></math>, revenue is <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>a</mi><mi>S</mi><mo>−</mo><mi>b</mi><msup><mi>S</mi><mn>2</mn></msup></mrow></math>, giving a mixed-integer quadratic program (MIQP).

## Why bound revenue separately for each product?

Revenue is also concave in sales volume for constant elasticity above 1 and for the [logit model used in the paper](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=26). Outer approximation (OA) exploits this concavity. Every tangent to the revenue curve gives an upper bound.

For each product <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>j</mi></mrow></math> and period <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>t</mi></mrow></math>, the authors introduce a revenue variable <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math> and impose <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>≤</mo><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo></mrow></math> in [Section 5.3](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=21). Maximizing profit makes each inequality tight. The optimal value stays the same, but the bound during optimization can improve.

Consider a sales plan where the tangent from the first iteration gives a tighter upper bound for C and the tangent from the second is tighter for D. Approximating total revenue in one cut pairs tangents from the same iteration. **Separate cuts let us use the first tangent for C and the second for D.** Let <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi></mrow></math> index the iteration and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math> denote the corresponding tangent value. Then the left side below selects a tangent for each product and period.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><munder><mo>min</mo><mi>k</mi></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup><mo>≤</mo><munder><mo>min</mo><mi>k</mi></munder><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math></div>
</div>

In the [38-process network with logit demand](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=23), separating revenue terms cut solution time for the deterministic problem from 15,341 to 6.57 seconds. The number of nonlinear subproblem solves fell from 1,571 to 15. On the same network, the stochastic problem took 19.75 seconds instead of 2,708.

## How do demand model errors affect the optimal plan?

With [linear demand in the first example](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=16), the deterministic plan buys 155 tonnes of raw material. The stochastic plan generally sets lower prices, sells more and buys all 270 tonnes under contract.

Fixing the contracts and sales volumes from the deterministic plan and reoptimizing operations in each scenario yields an expected profit of $190.47. Optimizing the contracts and sales volumes as well raises it to $259.69. The $69.22 difference is the [value of the stochastic solution (VSS)](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=17).

In [equations (17) to (19)](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=11), the demand model residual <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>ε</mi><mi>ω</mi></msub></mrow></math> enters as an adjustment to the selling price. The [sales volume](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=12) <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math> has no scenario index <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ω</mi></mrow></math>. For one product in one month, we can take <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math> outside the expectation.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>R</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">[</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>+</mo><msub><mi>ε</mi><mi>ω</mi></msub><mo stretchy="false">]</mo><mi>S</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>𝔼</mi><mo stretchy="false">[</mo><msub><mi>R</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo stretchy="false">]</mo><mo>=</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>S</mi><mo>+</mo><mi>S</mi><mi>𝔼</mi><mo stretchy="false">[</mo><msub><mi>ε</mi><mi>ω</mi></msub><mo stretchy="false">]</mo></mrow></math></div>
</div>

The residual appears in no constraint. **At a fixed mean, changing its variance leaves the expected profit of every plan unchanged.** Spot purchases can vary with the spot price, so the mean price alone generally cannot determine expected procurement costs.

The authors drew the residuals from zero-mean normal distributions. Averaging the ten entries per product in [Table C.23](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=29) gives −$0.158 per tonne for C and +$1.121 for D. Selling 10 tonnes of D yields $11.21 more in expected revenue than setting the residual to zero. Keep the spot price scenarios and replace each product’s residuals with their sample mean. The residual variance falls to zero, yet the VSS remains $69.22.

What if we set only the price <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi></mrow></math> in advance and choose sales after observing demand <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>p</mi><mo stretchy="false">)</mo></mrow></math>?

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>S</mi><mi>ω</mi></msub><mo>≤</mo><msub><mi>D</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>p</mi><mo stretchy="false">)</mo><mo>,</mo><mspace width="2em" /><msub><mi>R</mi><mi>ω</mi></msub><mo>=</mo><mi>p</mi><msub><mi>S</mi><mi>ω</mi></msub></mrow></math></div>
</div>

Revenue now contains a product of two decision variables, which complicates global optimization. Sales can also differ at the same mean demand. Suppose we have 10 tonnes available and demand is equally likely to be 8 or 12 tonnes. Mean demand is 10 tonnes, but we can sell at most 8 and 10 tonnes respectively, for expected sales of at most 9 tonnes.

<!-- ko -->

[첫 번째 예제](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=14)에서 원료 A를 가공해 중간재 B를 만든다. B를 어느 공정에 보내느냐에 따라 제품 C와 D의 생산량이 달라진다. 재고로 남길 수 있는 건 [D뿐이고 한도는 6톤](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=27)이다. 원료를 싸게 살 기회가 생겨도 두 제품을 얼마나 팔 수 있을지부터 따져야 한다.

저자들은 6개월의 생산계획을 [2단계 확률계획 문제](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=10)로 풀었다. 여섯 달치 구매계약과 계약 물량, 제품별 월간 판매량을 먼저 정한다. 시장 상황이 드러나면 현물시장에서 원료를 얼마나 더 살지, 각 공정을 얼마나 돌리고 D를 얼마나 남길지 정한다.

## 구매량과 판매량에 따라 달라지는 단가

[전량 할인 계약](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=28)으로 A를 39톤 사면 톤당 3.06달러로 총 119.34달러다. 40톤부터는 전량에 톤당 2.38달러를 적용한다. 1톤을 더 사면 총구매비가 95.20달러로 오히려 24.14달러 줄어든다.

[20톤을 초과한 물량만 할인](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=27)받는 계약도 있다. [3개월 계약](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=28)은 톤당 1.70달러로 더 싸지만 매달 30톤 이상 사야 한다. 전량 할인처럼 구매비가 불연속이어도 [Park 등(2006)의 정식화](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=24)를 쓰면 선형식으로 표현할 수 있다. 구간마다 구매량 변수를 따로 두고 이진변수로 한 구간만 선택한다.

제품 판매량 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math>를 정하면 [역수요함수](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=9)로 단가 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo></mrow></math>를 구한다. 물질수지에는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math>가 그대로 들어가고 매출 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>R</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>S</mi></mrow></math>에 비선형성이 남는다. 단가가 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>a</mi><mo>−</mo><mi>b</mi><mi>S</mi></mrow></math>로 내려가면 매출은 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>a</mi><mi>S</mi><mo>−</mo><mi>b</mi><msup><mi>S</mi><mn>2</mn></msup></mrow></math>이므로 전체 문제는 혼합정수 이차계획(MIQP)이 된다.

## 매출 상한을 제품별로 구하는 이유

가격탄력성이 1보다 큰 고정탄력성 모형과 [논문의 로짓 모형](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=26)에서도 매출은 판매량에 대해 오목하다. 외부근사법(outer approximation, OA)에서는 이 성질을 이용해 매출 곡선에 그은 접선으로 매출의 상한을 잡는다.

[5.3절](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=21)에서 저자들은 제품 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>j</mi></mrow></math>와 기간 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>t</mi></mrow></math>마다 매출 변수 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math>를 두고 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>≤</mo><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo></mrow></math>를 추가했다. 이익을 최대화하면 등호가 성립하므로 최적값은 그대로다. 달라지는 건 계산 도중에 쓰는 상한이다.

같은 판매계획을 평가할 때 C는 첫 번째 반복에서 그은 접선이, D는 두 번째 반복에서 그은 접선이 더 낮다고 하자. 매출을 합쳐서 근사하면 같은 반복에서 얻은 접선끼리 더해야 한다. **매출을 나누면 C에는 첫 번째, D에는 두 번째 접선을 쓸 수 있다.** <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi></mrow></math>번째 반복에서 얻은 접선의 값을 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math>라 쓰면 왼쪽이 제품과 기간별로 접선을 고른 상한이다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><munder><mo>min</mo><mi>k</mi></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup><mo>≤</mo><munder><mo>min</mo><mi>k</mi></munder><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math></div>
</div>

[공정 38개에 로짓 모형을 적용한 실험](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=23)에서 매출을 나누자 결정론적 문제의 계산 시간이 15,341초에서 6.57초로 줄었다. 비선형 하위 문제를 푼 횟수는 1,571회에서 15회로 줄었다. 같은 공정망의 확률계획 문제는 2,708초가 걸리던 계산을 19.75초 만에 끝냈다.

## 수요모형의 오차가 최적해에 미치는 영향

[첫 번째 예제의 선형 수요모형](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=16)으로 돌아가 보자. 결정론적 모형에서는 원료를 155톤 샀다. 확률계획에서는 제품 가격을 대체로 낮춰 더 많이 팔고 원료 270톤을 전량 계약으로 샀다.

결정론적 모형에서 정한 구매계약과 판매량을 고정하고 시나리오별로 운영을 다시 최적화하면 기대이익은 190.47달러다. 구매계약과 판매량까지 함께 최적화하면 259.69달러로 늘어난다. 이 차이 69.22달러가 [확률해의 가치(VSS)](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=17)다.

그런데 [식 (17)~(19)](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=11)에서 수요모형의 오차 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>ε</mi><mi>ω</mi></msub></mrow></math>는 판매단가에 더해진다. [판매량](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=12) <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math>에는 시나리오 첨자 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>ω</mi></mrow></math>가 없다. 한 제품의 한 달 매출을 평균 낼 때 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math>를 기댓값 밖으로 꺼낼 수 있다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>R</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mo stretchy="false">[</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>+</mo><msub><mi>ε</mi><mi>ω</mi></msub><mo stretchy="false">]</mo><mi>S</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>𝔼</mi><mo stretchy="false">[</mo><msub><mi>R</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo stretchy="false">]</mo><mo>=</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>S</mi><mo>+</mo><mi>S</mi><mi>𝔼</mi><mo stretchy="false">[</mo><msub><mi>ε</mi><mi>ω</mi></msub><mo stretchy="false">]</mo></mrow></math></div>
</div>

오차는 제약식에도 들어가지 않는다. **오차의 평균이 같으면 분산이 달라져도 모든 계획의 기대이익이 그대로다.** 반면 원료는 현물가격에 따라 구매량을 바꿀 수 있어 평균 가격만으로는 기대 구매비를 구하기 어렵다.

저자들은 평균이 0인 정규분포에서 오차를 뽑았다. 그런데 [표 C.23](https://egon.cheme.cmu.edu/Papers/Contract_Pricing_CACE_Calfa.pdf#page=29)에 실린 오차 10개씩을 직접 평균 내면 C는 톤당 −0.158달러, D는 +1.121달러다. D를 10톤 팔면 오차를 0으로 둘 때보다 기대매출이 11.21달러 늘어난다. 현물가격 시나리오는 그대로 두고 제품별 오차를 각각의 표본평균으로 대체하면 분산은 0이 되지만 VSS는 여전히 69.22달러다.

판매가격 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi></mrow></math>만 먼저 정하고 실제 수요 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>D</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>p</mi><mo stretchy="false">)</mo></mrow></math>를 본 뒤 판매량을 정하면 어떨까?

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>S</mi><mi>ω</mi></msub><mo>≤</mo><msub><mi>D</mi><mi>ω</mi></msub><mo stretchy="false">(</mo><mi>p</mi><mo stretchy="false">)</mo><mo>,</mo><mspace width="2em" /><msub><mi>R</mi><mi>ω</mi></msub><mo>=</mo><mi>p</mi><msub><mi>S</mi><mi>ω</mi></msub></mrow></math></div>
</div>

매출에 두 결정변수의 곱이 들어가 전역 최적화가 어려워진다. 대신 같은 평균 수요에서도 판매량이 달라질 수 있다. 팔 물량이 10톤인데 수요가 같은 확률로 8톤 또는 12톤이면 평균 수요는 10톤이다. 실제로는 8톤과 10톤까지 팔 수 있으니 평균 판매량은 최대 9톤이다.

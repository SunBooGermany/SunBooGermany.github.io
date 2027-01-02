---
layout: post
title: "Joint Optimization of Procurement Contracts and Product Prices"
title_ko: "원료 구매계약과 제품 가격의 동시 최적화"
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
paper_title: ""
authors: "B. A. Calfa, I. E. Grossmann"
venue: "Computers & Chemical Engineering 82, 330–343"
year: "2015"
doi: ""
arxiv: ""
source_url: ""
tags:
  - "procurement contracts"
  - "price optimization"
  - "process networks"
  - "mixed-integer nonlinear programming"
  - "outer approximation"
  - "MILP reformulation"
excerpt: "Buying raw materials in bulk lowers the unit cost, but selling the extra output may require a price cut. Calfa and Grossmann model both decisions in one MINLP and reduce solution time by approximating revenue separately for each product and period."
excerpt_ko: "원료를 많이 사면 단가가 내려가지만 늘어난 생산량을 팔려면 제품 가격도 낮춰야 한다. Calfa와 Grossmann은 구매계약과 판매가격을 하나의 MINLP에서 결정하고, 제품과 기간별로 매출을 따로 근사해 계산 시간을 줄였다."
language: "en-ko"
has_korean_note: false
---

A plant converts raw material A into intermediate B, then splits B between two processes that produce C and D. Only D can be stored. Which contracts should the plant sign, how much A should it buy, and at what prices and volumes should it sell C and D to maximize profit over the next six months?

In the paper, the firm commits to contracts and sales volumes before adjusting spot purchases and production to market conditions. The reformulation in Section 5.3 also applies to the deterministic model.

## Formulating procurement and pricing as an MINLP

Suppose the firm selects the bulk discount contract in the first example. A costs $3.06 per tonne below 40 tonnes. At 40 tonnes, the price drops to $2.38 for the entire order. The monthly purchase limit is 60 tonnes. Appendix A splits the purchase quantity <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>q</mi></mrow></math> between two price brackets to express cost <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>K</mi></mrow></math> linearly.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>q</mi><mo>=</mo><msub><mi>q</mi><mn>1</mn></msub><mo>+</mo><msub><mi>q</mi><mn>2</mn></msub><mo>,</mo><mspace width="2em" /><mi>K</mi><mo>=</mo><mn>3.06</mn><msub><mi>q</mi><mn>1</mn></msub><mo>+</mo><mn>2.38</mn><msub><mi>q</mi><mn>2</mn></msub></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>q</mi><mn>1</mn></msub><mo>≤</mo><mn>40</mn><msub><mi>y</mi><mn>1</mn></msub><mo>,</mo><mspace width="2em" /><mn>40</mn><msub><mi>y</mi><mn>2</mn></msub><mo>≤</mo><msub><mi>q</mi><mn>2</mn></msub><mo>≤</mo><mn>60</mn><msub><mi>y</mi><mn>2</mn></msub></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>y</mi><mn>1</mn></msub><mo>+</mo><msub><mi>y</mi><mn>2</mn></msub><mo>=</mo><mn>1</mn><mo>,</mo><mspace width="2em" /><msub><mi>y</mi><mn>1</mn></msub><mo>,</mo><msub><mi>y</mi><mn>2</mn></msub><mo>∈</mo><mo stretchy="false">{</mo><mn>0</mn><mo>,</mo><mn>1</mn><mo stretchy="false">}</mo></mrow></math></div>
</div>

Selecting one bracket forces the quantity in the other to zero. Both allow exactly 40 tonnes, so maximizing profit selects the cheaper bracket at that point. With fixed selling prices, the model is a mixed-integer linear program (MILP).

The authors use sales volume <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math> to determine the price <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo></mrow></math> through inverse demand. For product C, the constant-elasticity model in Table 3 gives

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mrow><mn>10</mn></mrow><mrow><msqrt><mrow><mi>S</mi></mrow></msqrt></mrow></mfrac><mo>,</mo><mspace width="2em" /><mi>R</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>S</mi><mo>=</mo><mn>10</mn><msqrt><mrow><mi>S</mi></mrow></msqrt></mrow></math></div>
</div>

Sales enter the material balance linearly, but revenue is nonlinear. Let <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>j</mi></mrow></math> index products and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>t</mi></mrow></math> index months, with sales volumes <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math>. Collect purchase, production and inventory quantities in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>x</mi></mrow></math>, with total cost <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math>. Binary variables <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>y</mi></mrow></math> select contracts and price brackets.

Grouping material balances, capacity limits and contract terms into linear constraints gives a mixed-integer nonlinear program (MINLP) for profit maximization.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>max</mo><mrow><mi>x</mi><mo>,</mo><mi>y</mi><mo>,</mo><mi>S</mi></mrow></munder><mspace width=".45em" /><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo><mo>−</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>A</mi><mi>x</mi><mo>+</mo><mi>B</mi><mi>y</mi><mo>+</mo><mi>D</mi><mi>S</mi><mo>≤</mo><mi>b</mi><mo>,</mo><mspace width="2em" /><mi>y</mi><mo>∈</mo><mo stretchy="false">{</mo><mn>0</mn><mo>,</mo><mn>1</mn><msup><mo stretchy="false">}</mo><mi>n</mi></msup></mrow></math></div>
</div>

## Why move revenue into the constraints in Section 5.3?

The authors keep the linear constraints and introduce a revenue variable <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math> for each product and period. Equation (31) applies this formulation to constant-elasticity demand and equation (32) to logit demand.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>max</mo><mrow><mi>x</mi><mo>,</mo><mi>y</mi><mo>,</mo><mi>S</mi><mo>,</mo><mi>r</mi></mrow></munder><mspace width=".45em" /><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>−</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>≤</mo><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo><mspace width="2em" /><mo>∀</mo><mi>j</mi><mo>,</mo><mi>t</mi></mrow></math></div>
</div>

If <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math> falls short of actual revenue, we can raise the objective by the difference without changing production. At the optimum, <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>=</mo><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo></mrow></math>, so both models have the same optimal value. The objective is now linear, but the nonlinear revenue constraints mean we still have an MINLP.

Both revenue functions are concave for the parameters used in the paper. At iteration <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi></mrow></math>, outer approximation (OA) uses the tangent at the current sales volume <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>S</mi><mi>k</mi></msup></mrow></math> to bound revenue from above.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mi>L</mi><mi>k</mi></msup><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>R</mi><mo stretchy="false">(</mo><msup><mi>S</mi><mi>k</mi></msup><mo stretchy="false">)</mo><mo>+</mo><msup><mi>R</mi><mi>′</mi></msup><mo stretchy="false">(</mo><msup><mi>S</mi><mi>k</mi></msup><mo stretchy="false">)</mo><mo stretchy="false">(</mo><mi>S</mi><mo>−</mo><msup><mi>S</mi><mi>k</mi></msup><mo stretchy="false">)</mo></mrow></math></div>
</div>

Replacing each nonlinear revenue constraint with the tangents collected so far gives the **MILP master problem**.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>max</mo><mrow><mi>x</mi><mo>,</mo><mi>y</mi><mo>,</mo><mi>S</mi><mo>,</mo><mi>r</mi></mrow></munder><mspace width=".45em" /><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>−</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>A</mi><mi>x</mi><mo>+</mo><mi>B</mi><mi>y</mi><mo>+</mo><mi>D</mi><mi>S</mi><mo>≤</mo><mi>b</mi><mo>,</mo><mspace width="2em" /><mi>y</mi><mo>∈</mo><mo stretchy="false">{</mo><mn>0</mn><mo>,</mo><mn>1</mn><msup><mo stretchy="false">}</mo><mi>n</mi></msup></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>≤</mo><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo><mspace width="2em" /><mo>∀</mo><mi>j</mi><mo>,</mo><mi>t</mi><mo>,</mo><mi>k</mi></mrow></math></div>
</div>

The master can overestimate revenue, so its optimal value bounds profit from above. Fix the binary variables it selects and solve the nonlinear subproblem (NLP). A feasible solution gives a lower bound on maximum profit. Add tangents at the resulting sales volumes and repeat until the gap between bounds is within tolerance.

## Tighter bounds from the same tangents

The original formulation generates one cut on total revenue per NLP solve. The reformulation generates one cut for each product and period. With two products and six months in the first example, that gives 12 cuts per solve.

Consider two months of sales of product C. The tangents to <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>R</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mn>10</mn><msqrt><mrow><mi>S</mi></mrow></msqrt></mrow></math> at 4 and 16 tonnes are <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>10</mn><mo>+</mo><mn>2.5</mn><mi>S</mi></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>20</mn><mo>+</mo><mn>1.25</mn><mi>S</mi></mrow></math>, respectively.

Suppose monthly sales are <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">(</mo><mn>4</mn><mo>,</mo><mn>16</mn><mo stretchy="false">)</mo></mrow></math> tonnes in the first iteration and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">(</mo><mn>16</mn><mo>,</mo><mn>4</mn><mo stretchy="false">)</mo></mrow></math> in the second. Evaluate a plan to sell 4 tonnes in each month. The first cut caps total revenue at $20 + $25 = $45. The second gives $25 + $20 = $45.

**With separate cuts, we can use the first iteration’s tangent for month one and the second iteration’s tangent for month two.** The bound drops to $20 + $20 = $40. Writing <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math> for each tangent evaluated at the same sales plan gives

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><munder><mo>min</mo><mi>k</mi></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup><mo>≤</mo><munder><mo>min</mo><mi>k</mi></munder><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math></div>
</div>

One NLP solve gives sales volumes for every month. Each month’s revenue and slope at that volume give one cut. The right side of the inequality adds the two months first, then takes the smaller total. The left side **takes the smaller bound for each month first, then adds them.** With the same two NLP solves, the bound drops from $45 to the actual revenue of $40.

More cuts make the master larger. But if the profit bound for a contract cannot beat the profit of an existing feasible plan, we can rule out that contract without solving its NLP. In the deterministic case with 38 processes and logit demand, Table 6 reports a drop from 1,571 to 15 NLP solves and from 15,341 to 6.57 seconds.

## Reference

Calfa, B. A., & Grossmann, I. E. (2015). Optimal procurement contract selection with price optimization under uncertainty for process networks. *Computers & Chemical Engineering* (CACE), 82, 330–343. DOI 10.1016/j.compchemeng.2015.07.015

<!-- ko -->

한 공장에서 원료 A를 가공해 중간재 B를 만든다. B를 두 공정에 나눠 보내 제품 C와 D를 생산하는데 재고로 남길 수 있는 건 D뿐이다. 앞으로 6개월 동안 어떤 계약으로 A를 얼마나 사고, C와 D를 얼마에 얼마나 팔아야 이익이 가장 클까?

논문에서는 구매계약과 판매량을 먼저 정하고 시장 상황에 따라 현물 구매량과 생산량을 조정한다. 5.3절의 재정식화는 결정론적 모형에서도 똑같이 적용된다.

## 구매계약과 판매가격의 MINLP 정식화

논문의 첫 번째 예제에서 원료 A의 전량 할인 계약을 선택했다고 하자. 월 구매량이 40톤 미만이면 톤당 3.06달러, 40톤 이상이면 전량에 톤당 2.38달러를 적용한다. 월 구매 한도는 60톤이다. 부록 A에서는 구매량 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>q</mi></mrow></math>를 두 가격 구간으로 나눠 구매비 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>K</mi></mrow></math>를 선형식으로 쓴다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>q</mi><mo>=</mo><msub><mi>q</mi><mn>1</mn></msub><mo>+</mo><msub><mi>q</mi><mn>2</mn></msub><mo>,</mo><mspace width="2em" /><mi>K</mi><mo>=</mo><mn>3.06</mn><msub><mi>q</mi><mn>1</mn></msub><mo>+</mo><mn>2.38</mn><msub><mi>q</mi><mn>2</mn></msub></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>q</mi><mn>1</mn></msub><mo>≤</mo><mn>40</mn><msub><mi>y</mi><mn>1</mn></msub><mo>,</mo><mspace width="2em" /><mn>40</mn><msub><mi>y</mi><mn>2</mn></msub><mo>≤</mo><msub><mi>q</mi><mn>2</mn></msub><mo>≤</mo><mn>60</mn><msub><mi>y</mi><mn>2</mn></msub></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>y</mi><mn>1</mn></msub><mo>+</mo><msub><mi>y</mi><mn>2</mn></msub><mo>=</mo><mn>1</mn><mo>,</mo><mspace width="2em" /><msub><mi>y</mi><mn>1</mn></msub><mo>,</mo><msub><mi>y</mi><mn>2</mn></msub><mo>∈</mo><mo stretchy="false">{</mo><mn>0</mn><mo>,</mo><mn>1</mn><mo stretchy="false">}</mo></mrow></math></div>
</div>

이진변수로 한 구간을 고르면 다른 구간의 구매량은 0이다. 40톤에서는 두 구간이 모두 가능하지만 이익을 최대화하면 더 싼 두 번째 구간을 택한다. 판매단가가 고정돼 있다면 이 문제는 혼합정수 선형계획(MILP)이다.

그런데 이 논문에서는 판매량 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>S</mi></mrow></math>를 정하면 역수요함수로 단가 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo></mrow></math>를 구한다. 표 3의 고정탄력성 모형을 제품 C에 적용해 보자.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mrow><mn>10</mn></mrow><mrow><msqrt><mrow><mi>S</mi></mrow></msqrt></mrow></mfrac><mo>,</mo><mspace width="2em" /><mi>R</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>p</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mi>S</mi><mo>=</mo><mn>10</mn><msqrt><mrow><mi>S</mi></mrow></msqrt></mrow></math></div>
</div>

물질수지에는 판매량이 선형으로 들어가지만 매출은 비선형이다. 제품 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>j</mi></mrow></math>의 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>t</mi></mrow></math>월 판매량을 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math>라 하자. 구매량과 생산량, 재고량을 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>x</mi></mrow></math>로 묶으면 총비용은 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math>다. 계약 종류와 가격 구간은 이진변수 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>y</mi></mrow></math>로 고른다.

물질수지와 설비용량, 계약 조건을 선형 제약으로 묶으면 이익을 최대화하는 혼합정수 비선형계획(MINLP)이 된다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>max</mo><mrow><mi>x</mi><mo>,</mo><mi>y</mi><mo>,</mo><mi>S</mi></mrow></munder><mspace width=".45em" /><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo><mo>−</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>A</mi><mi>x</mi><mo>+</mo><mi>B</mi><mi>y</mi><mo>+</mo><mi>D</mi><mi>S</mi><mo>≤</mo><mi>b</mi><mo>,</mo><mspace width="2em" /><mi>y</mi><mo>∈</mo><mo stretchy="false">{</mo><mn>0</mn><mo>,</mo><mn>1</mn><msup><mo stretchy="false">}</mo><mi>n</mi></msup></mrow></math></div>
</div>

## 5.3절에서 매출을 제약식으로 옮긴 이유

저자들은 앞의 선형 제약을 그대로 두고 제품과 기간마다 매출 변수 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math>를 하나씩 추가했다. 식 (31)은 고정탄력성 모형에, 식 (32)는 로짓 모형에 이 방식을 적용한다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>max</mo><mrow><mi>x</mi><mo>,</mo><mi>y</mi><mo>,</mo><mi>S</mi><mo>,</mo><mi>r</mi></mrow></munder><mspace width=".45em" /><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>−</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>≤</mo><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo><mspace width="2em" /><mo>∀</mo><mi>j</mi><mo>,</mo><mi>t</mi></mrow></math></div>
</div>

매출 변수 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub></mrow></math>가 실제 매출보다 작으면 생산계획을 바꾸지 않고도 그 차이만큼 목적함수 값을 높일 수 있다. 따라서 최적해에서는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>=</mo><msub><mi>R</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo></mrow></math>이고 두 모형의 최적값은 같다. 목적함수는 선형이 됐지만 매출 제약이 비선형이므로 여전히 MINLP다.

논문에서 쓴 두 모형의 매출함수는 모두 오목하다. 외부근사법(outer approximation, OA)은 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>k</mi></mrow></math>번째 반복에서 구한 판매량 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>S</mi><mi>k</mi></msup></mrow></math>에서 접선을 그어 매출의 상한을 구한다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mi>L</mi><mi>k</mi></msup><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mi>R</mi><mo stretchy="false">(</mo><msup><mi>S</mi><mi>k</mi></msup><mo stretchy="false">)</mo><mo>+</mo><msup><mi>R</mi><mi>′</mi></msup><mo stretchy="false">(</mo><msup><mi>S</mi><mi>k</mi></msup><mo stretchy="false">)</mo><mo stretchy="false">(</mo><mi>S</mi><mo>−</mo><msup><mi>S</mi><mi>k</mi></msup><mo stretchy="false">)</mo></mrow></math></div>
</div>

이제 제품과 기간마다 비선형 매출 제약을 지금까지 구한 접선으로 대체하면 **MILP 마스터 문제**가 된다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>max</mo><mrow><mi>x</mi><mo>,</mo><mi>y</mi><mo>,</mo><mi>S</mi><mo>,</mo><mi>r</mi></mrow></munder><mspace width=".45em" /><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>−</mo><msup><mi>c</mi><mo>⊤</mo></msup><mi>x</mi></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>A</mi><mi>x</mi><mo>+</mo><mi>B</mi><mi>y</mi><mo>+</mo><mi>D</mi><mi>S</mi><mo>≤</mo><mi>b</mi><mo>,</mo><mspace width="2em" /><mi>y</mi><mo>∈</mo><mo stretchy="false">{</mo><mn>0</mn><mo>,</mo><mn>1</mn><msup><mo stretchy="false">}</mo><mi>n</mi></msup></mrow></math></div>
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>0</mn><mo>≤</mo><msub><mi>r</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo>≤</mo><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup><mo stretchy="false">(</mo><msub><mi>S</mi><mrow><mi>j</mi><mi>t</mi></mrow></msub><mo stretchy="false">)</mo><mspace width="2em" /><mo>∀</mo><mi>j</mi><mo>,</mo><mi>t</mi><mo>,</mo><mi>k</mi></mrow></math></div>
</div>

마스터 문제는 실제 매출보다 높은 값도 허용하므로 최대이익의 상한을 준다. 마스터가 고른 이진변수를 고정하고 비선형 하위 문제(NLP)를 푼다. 실행 가능한 해를 얻으면 그 이익이 하한이 된다. 이때 구한 판매량에서 새 접선을 그어 마스터에 추가하고 상한과 하한의 차이가 허용오차 이내로 줄 때까지 반복한다.

## 같은 접선으로 더 낮은 상한을 얻는 방법

원래 모형에서는 NLP를 한 번 풀 때 총매출에 대한 컷 하나를 얻는다. 매출을 나누면 제품과 기간의 조합마다 컷을 하나씩 얻는다. 첫 번째 예제에서는 제품이 2개이고 기간이 6개월이므로 한 번에 12개다.

제품 C의 두 달치 매출만 계산해 보자. <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>R</mi><mo stretchy="false">(</mo><mi>S</mi><mo stretchy="false">)</mo><mo>=</mo><mn>10</mn><msqrt><mrow><mi>S</mi></mrow></msqrt></mrow></math>에서 판매량이 4톤일 때 접선은 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>10</mn><mo>+</mo><mn>2.5</mn><mi>S</mi></mrow></math>, 16톤일 때는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mn>20</mn><mo>+</mo><mn>1.25</mn><mi>S</mi></mrow></math>다.

첫 번째 반복에서 월별 판매량이 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">(</mo><mn>4</mn><mo>,</mo><mn>16</mn><mo stretchy="false">)</mo></mrow></math>톤, 두 번째에서 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false">(</mo><mn>16</mn><mo>,</mo><mn>4</mn><mo stretchy="false">)</mo></mrow></math>톤이었다고 하자. 두 달 모두 4톤씩 파는 계획을 평가하면 첫 번째 컷의 상한은 20 + 25 = 45달러다. 두 번째 컷도 25 + 20 = 45달러다.

**월별로 컷을 나누면 첫 달에는 첫 번째 반복의 접선을, 둘째 달에는 두 번째 반복의 접선을 쓸 수 있다.** 상한은 20 + 20 = 40달러로 내려간다. 같은 판매계획에서 각 접선의 값을 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math>라 쓰면 이 차이를 부등식으로 쓸 수 있다.

<div style="overflow-x:auto;margin:1.12em 0;padding:.2em 0">
<div style="padding:.28em 0"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><munder><mo>min</mo><mi>k</mi></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup><mo>≤</mo><munder><mo>min</mo><mi>k</mi></munder><munder><mo>∑</mo><mrow><mi>j</mi><mo>,</mo><mi>t</mi></mrow></munder><msubsup><mi>L</mi><mrow><mi>j</mi><mi>t</mi></mrow><mi>k</mi></msubsup></mrow></math></div>
</div>

NLP를 한 번 풀면 모든 달의 판매량이 나온다. 각 달의 매출과 기울기로 컷을 하나씩 만들 수 있다. 위 부등식의 오른쪽은 두 달치를 먼저 더한 뒤 작은 합을 고른다. 왼쪽은 **달마다 더 작은 값을 골라 더한다.** 같은 두 번의 NLP 풀이로 매출 상한이 45달러에서 실제 매출인 40달러까지 내려간다.

컷이 늘면 마스터 문제는 커진다. 대신 어떤 계약의 이익 상한이 이미 찾은 계획의 이익을 넘지 못하면 그 계약은 NLP를 풀지 않고도 제외할 수 있다. 논문 표 6의 결정론적 로짓 모형(공정 38개)에서는 NLP 풀이 횟수가 1,571회에서 15회로, 계산 시간이 15,341초에서 6.57초로 줄었다.

## 출처

Calfa, B. A., & Grossmann, I. E. (2015). Optimal procurement contract selection with price optimization under uncertainty for process networks. *Computers & Chemical Engineering* (CACE), 82, 330–343. DOI 10.1016/j.compchemeng.2015.07.015

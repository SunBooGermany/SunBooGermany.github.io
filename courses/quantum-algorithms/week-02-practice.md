---
layout: course-resource
title: Week 2 · Ion, neutral atom and circuit experiments
title_ko: 2주차 · 이온·중성원자와 양자회로 실습
description: Read fluorescence records and track amplitudes through two-qubit gates.
description_ko: 형광으로 상태를 읽고 두 큐비트의 진폭이 게이트를 지날 때 어떻게 바뀌는지 추적합니다.
korean_metadata:
  title: 2주차 · 이온·중성원자와 양자회로 실습
  description: 형광으로 상태를 읽고 두 큐비트의 진폭이 게이트를 지날 때 어떻게 바뀌는지 추적합니다.
course_id: quantum-algorithms
permalink: /courses/quantum-algorithms/week-02-practice/
---

## Getting started

[Lecture and solutions](/courses/quantum-algorithms/week-02/) · [Download both PDFs and exercises](/assets/courses/quantum-algorithms/week-02-materials.zip)

Make a prediction, open an experiment and change one setting at a time. Compare simulated results with theoretical probabilities. Follow the slide links to check the calculations.

## Exercises

### 1. [No emission and first photon](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=dark)

At 1.2 units compare the dark probability with the probe off, with no emission and with the first photon detected. [Slide 9](/courses/quantum-algorithms/week-02/#en-page-9)

### 2. [Two rotation angles](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=pulse)

Apply a 2 μs pulse starting from 0 and from 1. Use the arrows to explain which amplitude becomes negative. [Slide 13](/courses/quantum-algorithms/week-02/#en-page-13)

### 3. [Address a site](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=address)

Find settings that flip only atom 5. Which atoms flip if only the global drive frequency changes? [Slide 20](/courses/quantum-algorithms/week-02/#en-page-20)

### 4. [Single-qubit gates](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=gates)

Apply H to the plus and minus inputs. Explain the two outcomes using sums and differences of amplitudes. [Slide 26](/courses/quantum-algorithms/week-02/#en-page-26)

### 5. [CZ and entanglement](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=cz)

Compare the distribution just after CZ with that after one more H on B. When does the sign change become visible? [Slide 34](/courses/quantum-algorithms/week-02/#en-page-34)

### 6. [The second CNOT](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=interf)

Set the first phase to 0°, 90° and 180°. Tabulate the probability of reading A as 1 with one or two CNOTs. [Slide 37](/courses/quantum-algorithms/week-02/#en-page-37)

### 7. [Mid-circuit readout](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=mid)

Compare skipping the B readout with measuring B and discarding its value. Which outputs reveal an intermediate measurement? [Slide 38](/courses/quantum-algorithms/week-02/#en-page-38)

### 8. [Feed-forward](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=feed)

Compare fixed and adaptive pulses. Find a rule that gives the same final value of A for either B result. [Slide 40](/courses/quantum-algorithms/week-02/#en-page-40)

### 9. [Order and inverse](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=order)

Start in 10. Repeat the first pair of gates in the same order and then try the reverse order. Which recovers the input? [Slide 42](/courses/quantum-algorithms/week-02/#en-page-42)

### 10. [Middle gate](/assets/courses/quantum-algorithms/lab.html?lang=en&lab=final)

Place no gate, Z on B or CZ between the CNOTs. Use the amplitudes just before step ③ to predict the final readout. [Slide 45](/courses/quantum-algorithms/week-02/#en-page-45)

<!-- ko -->

## 실습 준비

[강의노트와 풀이](/courses/quantum-algorithms/week-02/) · [한영 PDF와 실습 내려받기](/assets/courses/quantum-algorithms/week-02-materials.zip)

먼저 결과를 예상한 뒤 실험 제목을 눌러 조건을 하나씩 바꿔 보세요. 관측값을 이론 확률과 비교하고, 아래에 표시한 강의 쪽에서 계산을 확인하세요.

## 독립 실습

### 1. [무방출과 첫 광자](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=dark)

1.2칸에서 측정광을 끈 경우, 무방출 기록, 첫 광자 검출을 비교합니다. 각 경우에 어두울 확률을 적으세요. [강의 9쪽](/courses/quantum-algorithms/week-02/#ko-page-9)

### 2. [두 가지 회전각](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=pulse)

초기 상태를 0과 1로 바꿔 가며 2 μs 펄스를 줍니다. 어느 성분에 마이너스가 생기는지 화살표로 설명하세요. [강의 13쪽](/courses/quantum-algorithms/week-02/#ko-page-13)

### 3. [원자 선택](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=address)

5번 원자만 반전시키는 설정을 찾습니다. 전체 구동 주파수만 바꾸면 어느 원자가 뒤집히나요? [강의 20쪽](/courses/quantum-algorithms/week-02/#ko-page-20)

### 4. [한 큐비트 게이트](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=gates)

입력을 +와 −로 바꾸고 각각 H를 가합니다. 두 결과가 달라지는 이유를 진폭의 합과 차로 설명하세요. [강의 26쪽](/courses/quantum-algorithms/week-02/#ko-page-26)

### 5. [CZ와 얽힘](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=cz)

CZ 직후와 B에 H를 한 번 더 가한 뒤의 분포를 비교합니다. 부호 변화가 언제 확률에 드러나나요? [강의 34쪽](/courses/quantum-algorithms/week-02/#ko-page-34)

### 6. [두 번째 CNOT](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=interf)

첫 펄스의 위상이 0°, 90°, 180°일 때 CNOT을 한 번 또는 두 번 씁니다. A가 1일 확률을 표로 만드세요. [강의 37쪽](/courses/quantum-algorithms/week-02/#ko-page-37)

### 7. [중간 측정](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=mid)

B를 측정하고 결과를 버린 경우와 측정하지 않은 경우를 비교합니다. 어떤 출력이 중간 측정의 증거가 되나요? [강의 38쪽](/courses/quantum-algorithms/week-02/#ko-page-38)

### 8. [피드포워드](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=feed)

고정 펄스와 조건부 펄스를 각각 적용합니다. B의 두 결과에서 A가 같은 값이 되는 조건을 찾으세요. [강의 40쪽](/courses/quantum-algorithms/week-02/#ko-page-40)

### 9. [순서와 역연산](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=order)

입력을 10으로 두고 처음 게이트 두 개를 같은 순서로 반복하거나 역순으로 적용합니다. 어느 쪽이 입력을 복원하나요? [강의 42쪽](/courses/quantum-algorithms/week-02/#ko-page-42)

### 10. [가운데 게이트](/assets/courses/quantum-algorithms/lab.html?lang=ko&lab=final)

두 CNOT 사이에 조작을 생략하거나 Z(B) 또는 CZ를 넣습니다. ③ 직전의 진폭을 보고 마지막 판독을 예측하세요. [강의 45쪽](/courses/quantum-algorithms/week-02/#ko-page-45)

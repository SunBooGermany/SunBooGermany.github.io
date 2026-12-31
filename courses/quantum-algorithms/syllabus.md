---
layout: course-note
title: Syllabus · Foundations of Quantum Algorithms
title_ko: 강의계획서 · 양자 알고리즘의 기초
description: A ten-week introduction to how quantum devices, circuits and algorithms use interference to search and estimate probabilities.
description_ko: 양자 장치와 회로에서 간섭이 일어나는 원리를 익히고 검색과 확률 추정에 응용하는 10주 과정입니다.
material_label: Syllabus
material_label_ko: 강의 계획
syllabus_style: monochrome
pdf_en: /assets/courses/quantum-algorithms/syllabus-en.pdf
pdf_ko: /assets/courses/quantum-algorithms/syllabus-ko.pdf
korean_metadata:
  title: 강의계획서 · 양자 알고리즘의 기초
  description: 양자 장치와 회로에서 간섭이 일어나는 원리를 익히고 검색과 확률 추정에 응용하는 10주 과정입니다.
course_id: quantum-algorithms
permalink: /courses/quantum-algorithms/syllabus/
---

## Course purpose

How can a laser pulse applied to an ion and a microwave pulse sent to a superconducting circuit implement the same quantum gate? We examine how each device prepares, controls and measures a qubit. Simulations show how superposition and interference affect the results.

We describe each gate mathematically as an operator, then trace how operators work together in an algorithm. In Grover’s search, we ask how a change of sign can help us find an item. In phase and amplitude estimation, we follow the steps that let us infer a quantity such as mean procurement cost from measurement results.

## Audience and prerequisites

This ten-week course is for students and engineers new to quantum computing. Introductory physics, matrix operations and the complex plane are helpful background. No prior study of these topics is required. We explain the concepts as they arise. The first two weeks of experiments run in a browser.

## Learning outcomes

1. Identify the two states of a qubit, the control signal and the readout in each device.
2. Predict how a phase change affects the probabilities at the two outputs of an interferometer.
3. Track amplitudes through a two-qubit circuit and compare joint and individual readouts.
4. Specify an oracle and undo temporary calculations without erasing the desired result.
5. Explain how two reflections change the probability of finding a marked item.
6. Estimate a mean from a measured probability and compare errors with oracle call counts.

## Ten-week sequence

{% assign course = site.data.courses | where: 'id', page.course_id | first %}

| Week | Topic and scope | Required output |
| --- | --- | --- |
{% for week in course.weeks %}| {{ week.number }} | **{{ week.title }}.** {{ week.topics }} | {{ week.deliverable }} |
{% endfor %}

## Core sources

- IBM Quantum Learning, [Basics of quantum information](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information) and [Fundamentals of quantum algorithms](https://quantum.cloud.ibm.com/learning/en/courses/fundamentals-of-quantum-algorithms).
- G. Brassard, P. Høyer, M. Mosca and A. Tapp, [Quantum Amplitude Amplification and Estimation](https://arxiv.org/abs/quant-ph/0005055).

<!-- ko -->

## 과목의 목적

이온에 레이저를 비추는 장치와 초전도 회로에 마이크로파를 보내는 장치는 어떻게 같은 양자 게이트를 구현할까요? 각 장치에서 큐비트를 준비하고 조작한 뒤 어떻게 측정하는지 살펴봅니다. 모의실험으로 중첩과 간섭이 측정 결과에 미치는 영향을 확인합니다.

각 게이트의 작용을 수학적으로 표현하는 연산자를 배우고, 알고리즘에서 이 연산자들을 어떻게 조합하는지 살펴봅니다. 그로버 검색에서는 진폭의 부호를 바꾸는 일이 원하는 항목을 찾는 데 어떻게 도움이 되는지 계산합니다. 위상 추정과 진폭 추정을 배운 뒤에는 측정 결과로 여러 수요 시나리오의 평균 조달비용을 추정합니다.

## 수강 대상과 선수 지식

양자컴퓨팅을 처음 접하는 학생과 엔지니어를 위한 10주 과정입니다. 일반물리학의 기초와 행렬 연산, 복소평면을 알면 도움이 됩니다. 미리 공부할 필요는 없습니다. 필요한 개념은 수업에서 설명합니다. 첫 두 주의 실습은 웹 브라우저에서 진행합니다.

## 학습 목표

1. 각 장치에서 큐비트를 이루는 두 상태와 제어 신호, 판독 방법을 설명합니다.
2. 경로의 위상을 바꿨을 때 간섭계의 두 검출기에서 나타날 확률을 계산합니다.
3. 두 큐비트 회로에서 진폭을 추적하고 하나만 읽을 때와 둘 다 읽을 때를 비교합니다.
4. 오라클의 입출력을 정하고 필요한 결과를 보존하면서 중간 계산을 되돌립니다.
5. 두 번의 반사로 표시된 항목을 찾을 확률이 어떻게 바뀌는지 설명합니다.
6. 측정 확률에서 평균을 추정하고 추정 오차와 오라클 호출 수를 비교합니다.

## 10주 구성

| 주차 | 주제와 범위 | 필수 결과물 |
| --- | --- | --- |
{% for week in course.weeks %}| {{ week.number }} | **{{ week.title_ko }}.** {{ week.topics_ko }} | {{ week.deliverable_ko }} |
{% endfor %}

## 핵심 참고자료

- IBM Quantum Learning, [Basics of quantum information](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information)과 [Fundamentals of quantum algorithms](https://quantum.cloud.ibm.com/learning/en/courses/fundamentals-of-quantum-algorithms).
- G. Brassard, P. Høyer, M. Mosca, A. Tapp, [Quantum Amplitude Amplification and Estimation](https://arxiv.org/abs/quant-ph/0005055).

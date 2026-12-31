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

Two light sources produce the same number of clicks at each detector. What experiment can tell them apart? We start by recombining the paths and tracing each contribution to a detector. We then follow the same reasoning through superconducting circuits, trapped ions and neutral atoms.

The next step is to design a circuit around a question. To find an investment that meets a demand threshold, what should the circuit mark? To estimate average procurement cost, what should a single measurement tell us? Each example connects a physical observation to an algorithm and the cost of running it.

## Audience and prerequisites

This ten-week course is for students and engineers new to quantum computing. Familiarity with fractions, probabilities and angles is sufficient to start. The course introduces complex amplitudes and matrix operations as they arise. The opening experiments run in a browser.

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

두 광원에서 광자를 하나씩 보냈더니 두 검출기가 각각 절반씩 울렸습니다. 어떤 실험을 하면 두 광자를 준비한 방법이 달랐는지 알 수 있을까요? 두 광경로를 다시 합치고 각 경로가 검출 결과에 얼마나 기여하는지 추적합니다. 초전도 회로와 이온, 중성원자에서도 같은 원리로 측정 결과를 설명합니다.

이후에는 풀고 싶은 문제에 맞춰 회로를 설계합니다. 수요를 충족하는 투자안을 찾으려면 어떤 경우를 표시해야 할까요? 평균 조달비용을 추정하려면 어떤 값을 측정해야 할까요? 각 문제에서 측정할 값과 그 값을 얻기 위해 필요한 연산 횟수를 함께 따져 봅니다.

## 수강 대상과 선수 지식

양자컴퓨팅을 처음 접하는 학생과 엔지니어를 위한 10주 과정입니다. 분수와 확률, 각도의 의미를 알면 시작할 수 있습니다. 복소 진폭과 행렬 연산은 회로 계산에 필요한 시점에 소개합니다. 첫 두 주의 실습은 웹 브라우저에서 진행합니다.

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

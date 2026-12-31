---
layout: course-note
title: Week 1 · Qubits in optical paths and superconducting circuits
title_ko: 1주차 · 광자와 초전도 회로로 이해하는 큐비트
course_id: quantum-algorithms
permalink: /courses/quantum-algorithms/week-01/
description: Follow the clicks of a single photon, calculate interference and read out a microwave-driven qubit with a resonator.
description_ko: 광자 한 개가 남긴 검출 기록에서 출발해 간섭을 계산하고, 마이크로파로 만든 중첩을 공진기로 읽는다.
material_label: Week 1
material_label_ko: 1주차
updated: '2026-12-31'
pdf_en: /assets/courses/quantum-algorithms/week-01-en.pdf
pdf_ko: /assets/courses/quantum-algorithms/week-01-ko.pdf
korean_metadata:
  title: 1주차 · 광자와 초전도 회로로 이해하는 큐비트
  description: 광자 한 개가 남긴 검출 기록에서 출발해 간섭을 계산하고, 마이크로파로 만든 중첩을 공진기로 읽는다.
practice_note: /courses/quantum-algorithms/week-01-practice/
---

## Can two 50–50 sources give different results?

<p>Send one photon at a time. Only one detector clicks in each trial. After many trials, the totals are nearly equal.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/source-en.svg' | relative_url }}" alt="Can two 50–50 sources give different results?" /></figure>

<p>Where should the detectors go if we want to tell a coin-selected path from a path prepared by a beam splitter?</p>

<!-- lecture-page -->

## What counts as one trial?

<p>The source emits one photon. We record which output detector, D0 or D1, clicks. We then prepare a fresh photon.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/split-en.svg' | relative_url }}" alt="What counts as one trial?" /></figure>

<p><strong>Assumptions</strong>  The paths are lossless, the detectors never miss a photon, and there are no background counts. Each trial gives one record, 0 or 1.</p>

<p>Which assumptions would you check if both detectors clicked, or if neither clicked?</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## Counts and probabilities

<p><strong>Question</strong>  If both outputs have probability 50%, must each count be exactly 50 million in 100 million trials?</p>

<p>Let K count D1 clicks in independent trials with a fixed probability p. The mean count and its standard deviation are</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>E</mi><mo stretchy="false">[</mo><mi>K</mi><mo stretchy="false">]</mo><mo>&#x0003D;</mo><mi>N</mi><mi>p</mi><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>&#x003C3;</mi><mi>K</mi></msub><mo>&#x0003D;</mo><msqrt><mrow><mi>N</mi><mi>p</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x02212;</mo><mi>p</mi><mo stretchy="false">&#x00029;</mo></mrow></msqrt></mrow></math></div>

<table><thead><tr><th>Trials N</th><th>Mean count</th><th>Standard deviation</th></tr></thead><tbody><tr><td>100</td><td>50</td><td>5</td></tr><tr><td>100,000,000</td><td>50,000,000</td><td>5,000</td></tr></tbody></table>

<p><strong>Answer</strong>  The absolute deviation can grow. The standard deviation of the fraction drops from 5 to 0.005 percentage points. A probability sets no quota for any one run.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=counts">Photon counts</a></figcaption></figure>

<!-- lecture-page -->

## The two ports of a beam splitter

<div class="lecture-columns"><div><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/splitter.jpg' | relative_url }}" alt="A polarizing beam splitter on an optical mount" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Optical-beam-splitter_big.jpg">Geek3</a> · <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a> · Unmodified</figcaption></figure></div><div><p>The diagonal inside the cube is the interface between two prisms. Light can continue straight or leave through the side.</p><p>The photographed device separates polarizations. Our model uses a lossless splitter with equal transmission and reflection probabilities for the chosen input.</p><p>Detecting a photon ends the trial. To recombine the outputs we must remove the intermediate detectors.</p></div></div>

<!-- lecture-page -->

## One qubit encoded in two paths

<p>Call a photon in the upper path <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and a photon in the lower path <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. The digit inside the ket names a path in this experiment.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/paths-en.svg' | relative_url }}" alt="One qubit encoded in two paths" /></figure>

<p><strong>Question</strong>  Only the lower input is occupied. Which detector clicks if mirrors exchange the two paths before detection?</p>

<p><strong>Answer</strong>  The mirrors exchange the paths. The input <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> leaves in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, so the ideal detector D0 always clicks.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## Does one photon always mean one qubit?

<p>A qubit uses two distinguishable basis states and their coherent superpositions. Counting particles alone does not tell us what information was encoded.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/rails-en.svg' | relative_url }}" alt="Does one photon always mean one qubit?" /></figure>

<table><thead><tr><th>Available paths for one photon</th><th>Dimension</th><th>Possible encoding</th></tr></thead><tbody><tr><td>2</td><td>2</td><td>One qubit</td></tr><tr><td>3</td><td>3</td><td>One qutrit with three basis states</td></tr><tr><td>4</td><td>4</td><td>Label four paths 00, 01, 10, 11</td></tr></tbody></table>

<p>To interpret the labels as two qubits, specify how to manipulate each digit. Four path labels alone do not supply those controls.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1805.04410">High-dimensional optical quantum logic</a></figcaption></figure>

<!-- lecture-page -->

## Four paths or two pairs of paths?

<p>One photon has four paths with two-digit labels. In a second device two distinguishable photons, A and B, each have two paths. Both descriptions have four basis states.</p>

<table><thead><tr><th>Operation or event</th><th>One photon, four paths</th><th>Two photons, two paths each</th></tr></thead><tbody><tr><td>Flip the second digit</td><td>Swap 00↔01 and 10↔11</td><td>Exchange the two paths of B</td></tr><tr><td>Direct readout</td><td>One click among four ports</td><td>One click for A and one for B</td></tr><tr><td>Lose one photon</td><td>Both labels are lost</td><td>The other photon may survive</td></tr></tbody></table>

<p><strong>Scaling cost</strong>  Encoding n digits solely in the paths of one photon needs one path per possible string. Ten digits take 1,024 paths.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mn>2</mn><mrow><mn>10</mn></mrow></msup><mo>&#x0003D;</mo><mn>1024</mn></mrow></math></div>

<p>Separate carriers can travel to distant locations, but implementing a conditional operation between photons is challenging.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1805.04410">High-dimensional optical quantum logic</a></figcaption></figure>

<!-- lecture-page -->

## A coin-controlled source

<p>In experiment A a coin selects the upper or lower path. In B a photon enters one input of a beam splitter that prepares both paths.</p>

<table><thead><tr><th>Question</th><th>A · Coin</th><th>B · Ideal splitter</th></tr></thead><tbody><tr><td>Measure the paths directly?</td><td>50% each</td><td>50% each</td></tr><tr><td>Can preparation records predict the output?</td><td>Yes, from the coin record</td><td>No, from the input record alone</td></tr><tr><td>Recombine the paths?</td><td>Average probabilities over coin outcomes</td><td>Add amplitudes reaching the same output</td></tr></tbody></table>

<p><strong>Testable idea</strong>  Preparations with identical first measurements can respond differently to another operation. Insert a second splitter and compare the outputs.</p>

<p>Start fresh each time. A detected photon cannot be sent through a second stage.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a> · <a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## Period and phase difference

<p>Two people shake ropes at the same rate. If one starts late, the heights and directions of motion can differ at the same instant.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/wave-en.svg' | relative_url }}" alt="Period and phase difference" /></figure>

<p><strong>Question</strong>  For an eight-second period, what phase offsets correspond to delays of two and four seconds?</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mrow><mo stretchy="true" fence="true" form="prefix">&#x0007C;</mo><mi>&#x00394;</mi><mi>&#x003D5;</mi><mo stretchy="true" fence="true" form="postfix">&#x0007C;</mo></mrow><mo>&#x0003D;</mo><msup><mn>360</mn><mo>&#x02218;</mo></msup><mfrac><mrow><mi>&#x00394;</mi><mi>t</mi></mrow><mrow><mi>T</mi></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mn>360</mn><mo>&#x02218;</mo></msup><mfrac><mrow><mn>2</mn></mrow><mrow><mn>8</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mn>90</mn><mo>&#x02218;</mo></msup><mo>&#x0002C;</mo><mspace width="2em" /><msup><mn>360</mn><mo>&#x02218;</mo></msup><mfrac><mrow><mn>4</mn></mrow><mrow><mn>8</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mn>180</mn><mo>&#x02218;</mo></msup></mrow></math></div>

<p>Rope height is visible. For photons, we infer relative phase from the detection rates after interference.</p>

<!-- lecture-page -->

## Two speakers and one listening position

<p>Place two speakers playing the same tone in front of a microphone. Let the two pressure variations have equal magnitude at that point.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/arrows-en.svg' | relative_url }}" alt="Two speakers and one listening position" /></figure>

<p>Aligned contributions reinforce. A 180° offset cancels them at this point. Elsewhere the path lengths differ and sound may remain audible.</p>

<p>For a photon, the directed quantities we add are <strong>probability amplitudes</strong> for a specified outcome.</p>

<!-- lecture-page -->

## Reading a probability amplitude

<p>Direction represents phase and length represents magnitude. When indistinguishable alternatives reach one output, add the arrows first. Square the length of the sum to obtain the probability.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>&#x003C8;</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mi>a</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002C;</mo><mspace width="1em" /><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>0</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>a</mi><msup><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>2</mn></msup><mo>&#x0002C;</mo><mtext>&#x000A0;</mtext><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>b</mi><msup><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>2</mn></msup></mrow></math></div>

<table><thead><tr><th>Candidate (a, b)</th><th>P(0)</th><th>P(1)</th><th>Sum</th></tr></thead><tbody><tr><td>(1, 0)</td><td>1</td><td>0</td><td>1</td></tr><tr><td>(1/2, 1/2)</td><td>1/4</td><td>1/4</td><td>1/2</td></tr><tr><td>(1/√2, −1/√2)</td><td>1/2</td><td>1/2</td><td>1</td></tr></tbody></table>

<p><strong>Quiz</strong>  Do equal odds mean amplitudes of 1/2? Row two fails because its sum is only 1/2. With two lossless outputs, the common length r must satisfy</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>2</mn><msup><mi>r</mi><mn>2</mn></msup><mo>&#x0003D;</mo><mn>1</mn><mspace width="1em" /><mo>&#x021D2;</mo><mspace width="1em" /><mi>r</mi><mo>&#x0003D;</mo><mn>1</mn><mo>&#x0002F;</mo><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></math></div>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## Recombining paths at a second splitter

<p>One photon enters the first splitter. Mirrors direct the paths into different ports of the second splitter. Nothing records which path was taken.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/mzi-en.svg' | relative_url }}" alt="Recombining paths at a second splitter" /></figure>

<p>Omit the common mirror phase. Match the path lengths, arrival times and polarizations. A voltage changes only the phase in the lower arm.</p>

<p><strong>Prediction</strong>  If the paths have equal length, why do the contributions fail to reinforce at both detectors?</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## Pick an output, then count reflections

<p>For a symmetric lossless splitter choose 0° for transmission T and +90° for reflection R. The added phase is zero. Each route crosses two splitters, giving amplitude magnitude 1/2.</p>

<table><thead><tr><th>Output</th><th>Upper route</th><th>Lower route</th><th>Relative phase</th></tr></thead><tbody><tr><td>D0</td><td>R → T = 90°</td><td>T → R = 90°</td><td>0°</td></tr><tr><td>D1</td><td>R → R = 180°</td><td>T → T = 0°</td><td>180°</td></tr></tbody></table>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/ports-en.svg' | relative_url }}" alt="Pick an output, then count reflections" /></figure>

<p>Including the splitter phases gives parallel arrows at D0 and opposite arrows at D1. This explains the deterministic result at D0.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## Why assign a quarter turn to reflection?

<p>In the symmetric convention, transmission and reflection both have magnitude 1/√2. Let δ be the phase added on reflection and account for both outputs.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>A</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup></mrow><mn>2</mn></mfrac><mo>&#x0003D;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mn>1</mn></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>A</mi><mn>1</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><msup><mi>e</mi><mrow><mn>2</mn><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mo>&#x0002B;</mo><mn>1</mn></mrow><mn>2</mn></mfrac><mo>&#x0003D;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mi>cos</mi><mi>&#x003B4;</mi></mrow></math></div>

<p>Here <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup></mrow></math> is a unit arrow at angle δ. D0 already accounts for probability one, so D1 must have zero probability.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>cos</mi><mn>2</mn></msup><mi>&#x003B4;</mi><mo>&#x0003D;</mo><mn>1</mn><mspace width="1em" /><mo>&#x021D2;</mo><mspace width="1em" /><mi>&#x003B4;</mi><mo>&#x0003D;</mo><mi>&#x000B1;</mi><msup><mn>90</mn><mo>&#x02218;</mo></msup><mspace width="1em" /><mo stretchy="false">&#x00028;</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mtext>&#x000A0;</mtext><msup><mn>360</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<p><strong>Check</strong>  Assigning 0° or 180° gives total probability two. Other port conventions are possible if applied consistently across the whole device.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## From phase shift to detection probability

<p>Rotate the lower contribution by φ. The arrows at D0 have lengths 1/2 and enclose angle φ. Removing a common phase gives</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>A</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup></mrow><mn>2</mn></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup><mo stretchy="false">&#x00029;</mo><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>i</mi><mi>&#x003D5;</mi></mrow></msup><mo stretchy="false">&#x00029;</mo></mrow><mrow><mn>4</mn></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>2</mn><mo>&#x0002B;</mo><mn>2</mn><mi>cos</mi><mi>&#x003D5;</mi></mrow><mrow><mn>4</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mi>cos</mi><mn>2</mn></msup><mo stretchy="false">&#x00028;</mo><mi>&#x003D5;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<p>With only two exits, the remaining probability goes to D1.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>1</mn></msub><mo>&#x0003D;</mo><mn>1</mn><mo>&#x02212;</mo><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><msup><mi>sin</mi><mn>2</mn></msup><mo stretchy="false">&#x00028;</mo><mi>&#x003D5;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<table><thead><tr><th>Added phase</th><th>D0</th><th>D1</th><th>Interpretation</th></tr></thead><tbody><tr><td>0°</td><td>100%</td><td>0%</td><td>Constructive at D0</td></tr><tr><td>90°</td><td>50%</td><td>50%</td><td>Perpendicular arrows</td></tr><tr><td>180°</td><td>0%</td><td>100%</td><td>Constructive at D1</td></tr></tbody></table>

<figure class="qa-links"><figcaption>Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## Tuning one output with voltage

<p><strong>Question</strong>  Each volt adds 30° in the lower arm. Between 0 and 6 V, what setting gives D1 a 75% probability?</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/fringe-en.svg' | relative_url }}" alt="Tuning one output with voltage" /></figure>

<p><strong>Solution</strong>  The half-angle ranges from 0° to 90°. Its sine equals √3/2 at 60°.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>&#x003D5;</mi><mo>&#x0003D;</mo><mn>2</mn><mo stretchy="false">&#x00028;</mo><msup><mn>60</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msup><mn>120</mn><mo>&#x02218;</mo></msup><mo>&#x0002C;</mo><mspace width="1em" /><mi>V</mi><mo>&#x0003D;</mo><mn>120</mn><mo>&#x0002F;</mo><mn>30</mn><mo>&#x0003D;</mo><mn>4</mn><mtext>&#x000A0;</mtext><mi>&#x00056;</mi></mrow></math></div>

<p>D0 has a 25% probability. Exactly 25 clicks in 100 trials is not guaranteed.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=mzi">Splitter and voltage</a></figcaption></figure>

<!-- lecture-page -->

## Removing the second splitter

<p><strong>Question</strong>  The upper path acquires 90° on reflection. At 2 V the lower path gains 60°. What happens if we put a detector directly at the end of each path?</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/direct-en.svg' | relative_url }}" alt="Removing the second splitter" /></figure>

<p><strong>Solution</strong>  The phase difference is 30°. Each detector receives only one path, so each amplitude retains its magnitude.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mrow><mi mathvariant="normal">u</mi><mi mathvariant="normal">p</mi><mi mathvariant="normal">p</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi></mrow><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mi>P</mi><mo stretchy="false">&#x00028;</mo><mrow><mi mathvariant="normal">l</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">w</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi></mrow><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x0002F;</mo><msqrt><mrow><mn>2</mn></mrow></msqrt><msup><mo stretchy="false">&#x00029;</mo><mn>2</mn></msup><mo>&#x0003D;</mo><mn>1</mn><mo>&#x0002F;</mo><mn>2</mn></mrow></math></div>

<p>Reinstalling the splitter adds its own phases. D1 then has probability sin²(60°/2) = 25%.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=mzi">Splitter and voltage</a></figcaption></figure>

<!-- lecture-page -->

## A test that separates two preparations

<p>Set the added phase to zero. Insert the second splitter before detection. The coin source populates exactly one arm in each trial.</p>

<table><thead><tr><th>Preparation</th><th>Direct path readout</th><th>D0 after recombination</th></tr></thead><tbody><tr><td>Fair coin</td><td>1/2 each</td><td>1/2 from either arm</td></tr><tr><td>Coherent superposition</td><td>1/2 each</td><td>Reinforcement gives 1</td></tr></tbody></table>

<h3>With a coin</h3>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x000D7;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x000D7;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<h3>With preserved phase</h3>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><msup><mrow><mo stretchy="true" fence="true" form="prefix">&#x0007C;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="true" fence="true" form="postfix">&#x0007C;</mo></mrow><mn>2</mn></msup><mo>&#x0003D;</mo><mn>1</mn></mrow></math></div>

<p>One click at D0 is consistent with both models. Repeat the preparation to test their different predictions.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## Encoding a bit in two circuit levels

<p>The optical experiment used two paths. On a chip we assign the same labels to the ground and first excited states of one circuit.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/chip-en.svg' | relative_url }}" alt="Encoding a bit in two circuit levels" /></figure>

<p><strong>Sequence</strong>  Prepare the ground state. Apply a microwave pulse through the drive line. When the drive ends, send a separate probe to read out the state.</p>

<p>The label <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> denotes an excitation of the circuit. The device still encodes one qubit.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## Why the refrigerator dwarfs the chip

<div class="lecture-columns"><div><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/fridge.jpg' | relative_url }}" alt="Thermal stages and cables in a dilution refrigerator" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Dilution_Refrigerator_(39016294284).jpg">UCL Mathematical &amp; Physical Sciences</a> · <a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a> · Unmodified</figcaption></figure></div><div><p>The metal plates form successive temperature stages. Control and readout cables release heat at each stage on the way to the cold end.</p><p>A warmer circuit is more likely to occupy <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> through thermal excitation. Preparing a known <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> becomes harder.</p><p>A 5.2 GHz gap corresponds to about 0.25 K in temperature units. Noise arriving through the cables also affects the excited population.</p></div></div>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## Energy exchange in an LC circuit

<p>Charge a capacitor C and connect it to an inductor L. Energy in the electric field drives a current and builds the magnetic field around the coil.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/lc-en.svg' | relative_url }}" alt="Energy exchange in an LC circuit" /></figure>

<p>At zero capacitor voltage the current cannot stop abruptly. It keeps flowing and charges the capacitor with reversed polarity.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>E</mi><mi>C</mi></msub><mo>&#x0003D;</mo><mfrac><mrow><mi>C</mi><msup><mi>V</mi><mn>2</mn></msup></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>E</mi><mi>L</mi></msub><mo>&#x0003D;</mo><mfrac><mrow><mi>L</mi><msup><mi>I</mi><mn>2</mn></msup></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>E</mi><mi>C</mi></msub><mo>&#x0002B;</mo><msub><mi>E</mi><mi>L</mi></msub><mo>&#x0003D;</mo><mi>E</mi></mrow></math></div>

<p><strong>Lossless example</strong>  Of 100 J total, 30 J remains in the capacitor, leaving 70 J in the coil. These are macroscopic example values.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## The problem with equally spaced levels

<p>Think of energy gaps as step heights. A microwave drive at frequency f couples strongly when it matches the gap between two levels.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>E</mi><mi>j</mi></msub><mo>&#x02212;</mo><msub><mi>E</mi><mi>i</mi></msub><mo>&#x0003D;</mo><mi>h</mi><msub><mi>f</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math></div>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/levels-en.svg' | relative_url }}" alt="The problem with equally spaced levels" /></figure>

<p>An ideal LC oscillator has equal adjacent gaps. A drive intended for <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> can also drive <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> to |2⟩.</p>

<p><strong>Design goal</strong>  Separate the transition frequencies enough to select one. Planck’s constant h converts frequency into energy.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## What changes at a thin barrier?

<p>A Josephson junction can be made from two superconducting electrodes separated by a very thin insulator. Electron pairs can tunnel through the barrier.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/junction-en.svg' | relative_url }}" alt="What changes at a thin barrier?" /></figure>

<p>For the same materials a thicker barrier reduces tunneling. The supercurrent depends on the phase difference δ across the junction.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>I</mi><mo>&#x0003D;</mo><msub><mi>I</mi><mi>c</mi></msub><mi>sin</mi><mi>&#x003B4;</mi></mrow></math></div>

<p>This nonlinear relation makes the transmon levels unequally spaced. The junction phase δ and the relative phase of the qubit amplitudes are distinct quantities.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## Does zero current rule out tunneling?

<p><strong>Question</strong>  In an ideal junction with critical current 100 nA, define δ as left phase minus right phase. Which settings give maximal positive current?</p>

<table><thead><tr><th>Left</th><th>Right</th><th>Difference δ</th><th>Net supercurrent</th></tr></thead><tbody><tr><td>90°</td><td>0°</td><td>90°</td><td>100 × 1 = +100 nA</td></tr><tr><td>120°</td><td>30°</td><td>90°</td><td>100 × 1 = +100 nA</td></tr><tr><td>180°</td><td>0°</td><td>180°</td><td>100 × 0 = 0 nA</td></tr><tr><td>0°</td><td>90°</td><td>−90°</td><td>100 × (−1) = −100 nA</td></tr></tbody></table>

<p><strong>Answer</strong>  Adding the same angle to both phases leaves the difference unchanged. At 180° the net supercurrent vanishes while tunneling coupling remains.</p>

<p><strong>With one reading</strong>  Set the phase difference to 90°. The current then equals the critical current in this model.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=junction">Junction phase</a>　　 Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## What do frequency and duration control?

<p>In our example the two transition frequencies are 5.2 and 4.6 GHz. Select a transition by frequency, then control its evolution through drive strength and time.</p>

<table><thead><tr><th>Setting</th><th>Role</th><th>Example</th></tr></thead><tbody><tr><td>Frequency</td><td>Select a resonant transition</td><td>0↔1 at 5.2 GHz</td></tr><tr><td>Strength</td><td>Set rotation speed</td><td>Stronger drive, larger angle in the same time</td></tr><tr><td>Duration</td><td>Choose where to stop</td><td>Compare 10 and 20 ns</td></tr><tr><td>Phase</td><td>Set rotation axis</td><td>Different superpositions at equal duration</td></tr></tbody></table>

<p>A drive at 4.6 GHz can take an existing <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> component into |2⟩. Strong, short pulses can span a wide bandwidth and leak outside the computational space.</p>

<p><strong>Assumption</strong>  The next experiment uses fixed-strength resonant driving and neglects leakage and noise.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## Driving past the first inversion

<p>Start each run in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. Vary only the duration t of the 5.2 GHz drive. Measure once at the end. The first full inversion occurs at 20 ns.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/rabi-en.svg' | relative_url }}" alt="Driving past the first inversion" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msup><mi>sin</mi><mn>2</mn></msup><mspace width="negativethinmathspace" /><mrow><mo stretchy="true" fence="true" form="prefix">&#x00028;</mo><mfrac><mrow><mi>&#x003C0;</mi><mi>t</mi></mrow><mrow><mn>40</mn><mspace width="0.167em" /><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">s</mi></mrow></mrow></mfrac><mo stretchy="true" fence="true" form="postfix">&#x00029;</mo></mrow></mrow></math></div>

<p>The probability rises from one half at 10 ns to one at 20 ns, then falls to one half at 30 ns and zero at 40 ns. This periodic change is a Rabi oscillation.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=rabi">Rabi oscillation</a>　　 Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## Why can continued driving return the qubit to ground?

<p>Pushing a swing can supply or remove energy depending on timing. A resonant drive also couples levels in both directions. An energy measurement on the qubit has only two possible values here.</p>

<p>Choose the drive phase so the amplitudes are real. In the resonant two-level model equal time steps rotate the amplitude pair by equal angles. The angle α is proportional to duration.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mi>a</mi><mo>&#x0002C;</mo><mi>b</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false">&#x00028;</mo><mi>cos</mi><mi>&#x003B1;</mi><mo>&#x0002C;</mo><mi>sin</mi><mi>&#x003B1;</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0002C;</mo><mspace width="2em" /><mi>&#x003B1;</mi><mo>&#x0003D;</mo><mi>&#x003C0;</mi><mi>t</mi><mo>&#x0002F;</mo><mo stretchy="false">&#x00028;</mo><mn>40</mn><mspace width="0.167em" /><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">s</mi></mrow><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<table><thead><tr><th>Time</th><th>Amplitudes (a, b)</th><th>Excited probability</th></tr></thead><tbody><tr><td>10 ns</td><td>(+1/√2, +1/√2)</td><td>1/2</td></tr><tr><td>20 ns</td><td>(0, +1)</td><td>1</td></tr><tr><td>30 ns</td><td>(−1/√2, +1/√2)</td><td>1/2</td></tr><tr><td>40 ns</td><td>(−1, 0)</td><td>0</td></tr></tbody></table>

<p>At 10 and 30 ns the populations match but the relative phases differ by 180°. The overall sign at 40 ns is unobservable for the isolated state.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a> · <a href="https://arxiv.org/abs/2109.09648">Stevens et al. · Energetics of a single qubit gate</a></figcaption></figure>

<!-- lecture-page -->

## Is a superposition half an excitation?

<p><strong>Question</strong>  After a 10 ns drive, does every energy measurement return half the gap? Set the ground energy to zero and denote the gap by ΔE.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/energy-en.svg' | relative_url }}" alt="Is a superposition half an excitation?" /></figure>

<p><strong>Answer</strong>  A single result is 0 or ΔE. The mean over repeated preparations weights each possible energy by its probability.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>&#x027E8;</mi><mi>E</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="false">&#x00028;</mo><mn>0</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mi>&#x00394;</mi><mi>E</mi><mo>&#x0003D;</mo><mfrac><mrow><mi>&#x00394;</mi><mi>E</mi></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<p>A coherent superposition and a coin-selected mixture give the same mean. Another pulse can distinguish them.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/2109.09648">Stevens et al. · Energetics of a single qubit gate</a></figcaption></figure>

<!-- lecture-page -->

## One readout and conservation of energy

<p>Energy crosses the boundary of the qubit through the drive line. For a closed energy account include the source, field, measurement apparatus and surrounding environment.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>E</mi><mn>1</mn></msub><mo>&#x02212;</mo><msub><mi>E</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mi>h</mi><mi>f</mi><mo>&#x02248;</mo><mo stretchy="false">&#x00028;</mo><mn>6.626</mn><mo>&#x000D7;</mo><msup><mn>10</mn><mrow><mo>&#x02212;</mo><mn>34</mn></mrow></msup><mo stretchy="false">&#x00029;</mo><mo stretchy="false">&#x00028;</mo><mn>5.2</mn><mo>&#x000D7;</mo><msup><mn>10</mn><mn>9</mn></msup><mo stretchy="false">&#x00029;</mo><mtext>&#x000A0;</mtext><mi>&#x0004A;</mi></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>&#x00394;</mi><mi>E</mi><mo>&#x02248;</mo><mn>3.45</mn><mo>&#x000D7;</mo><msup><mn>10</mn><mrow><mo>&#x02212;</mo><mn>24</mn></mrow></msup><mtext>&#x000A0;</mtext><mi>&#x0004A;</mi></mrow></math></div>

<table><thead><tr><th>Drive duration</th><th>Mean qubit energy gain</th><th>Energy flow</th></tr></thead><tbody><tr><td>10 ns</td><td>ΔE/2</td><td>Net gain on average</td></tr><tr><td>20 ns</td><td>ΔE</td><td>First inversion</td></tr><tr><td>40 ns</td><td>0</td><td>Returned to the field under ideal driving</td></tr></tbody></table>

<p>Ground-state outcomes at the start and end imply zero net change. They cannot establish that no exchange occurred along the way. The final readout does not record the history of energy flow.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/2109.09648">Stevens et al. · Energetics of a single qubit gate</a></figcaption></figure>

<!-- lecture-page -->

## Two experiments measured at 40 ns

<p><strong>Question</strong>  Start in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and measure for the first time at 40 ns. Experiment A drives for 20 ns and waits for 20 ns. Experiment B drives for all 40 ns.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/wait-en.svg' | relative_url }}" alt="Two experiments measured at 40 ns" /></figure>

<p><strong>Prediction to test</strong>  Will the populations become equal during the wait in A?</p>

<p><strong>Solution</strong>  Without relaxation, switching off the drive leaves the energy populations unchanged. A stops in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and always reads 1. B completes a full cycle and always reads 0.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=rabi">Rabi oscillation</a></figcaption></figure>

<!-- lecture-page -->

## A single resonator readout

<p>Switch off the drive and probe at 7.000 GHz. The response of the coupled resonator depends on the qubit state. Compare its phase with a reference signal.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/probe-en.svg' | relative_url }}" alt="A single resonator readout" /></figure>

<table><thead><tr><th>Preparation</th><th>Resonance</th><th>Calibrated phase</th><th>Bit</th></tr></thead><tbody><tr><td>0</td><td>7.001 GHz</td><td>+45°</td><td>0</td></tr><tr><td>1</td><td>6.999 GHz</td><td>−45°</td><td>1</td></tr></tbody></table>

<p>These values illustrate one calibration. In an actual single-shot readout, a noisy response is classified into one of two groups.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## Averaging and immediate repetition

<p><strong>Question</strong>  Following a 10 ns drive, the two outputs +45° and −45° are equally likely. Does a single shot give 0°? What happens if we read the same qubit again just after observing −45°?</p>

<table><thead><tr><th>Protocol</th><th>Predicted record</th><th>Reason</th></tr></thead><tbody><tr><td>Fresh preparation</td><td>Equal chances of either sign</td><td>Same superposition each time</td></tr><tr><td>Single readout</td><td>One of the two values</td><td>One classified outcome</td></tr><tr><td>Immediate repeat after −45°</td><td>−45° with certainty</td><td>State 1 persists</td></tr></tbody></table>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mo>&#x0002B;</mo><msup><mn>45</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002B;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><msup><mn>45</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mn>0</mn><mo>&#x02218;</mo></msup></mrow></math></div>

<p>This is the arithmetic mean of the two calibrated phase values. The repeat prediction assumes ideal state-preserving readout, negligible relaxation and no classification errors.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## Reading hardware specifications

<p><strong>Case</strong>  Can we assign an existing chip’s performance to the Google system planned for MIT? Check the date and the device behind each claim.</p>

<table><thead><tr><th>Source</th><th>What is documented</th><th>Scope</th></tr></thead><tbody><tr><td>2024 Willow data sheet</td><td>105 physical qubits</td><td>Willow hardware</td></tr><tr><td>Chip 1 used for error correction</td><td>Mean CZ error 0.33%, mean relaxation time 68 μs</td><td>Averages for that experiment</td></tr><tr><td>MIT announcement, December 2026</td><td>Campus system expected to be available in 2028</td><td>A plan for future hardware</td></tr></tbody></table>

<p>Google’s superconducting architecture relies on cooling, microwave control and readout. The eventual model and performance require specifications for the delivered system.</p>

<p><strong>Check</strong>  Is 0.33% the failure rate of an entire circuit? It describes a two-qubit gate under specified conditions. Circuit length and readout errors also matter.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantumai.google/site-assets/downloads/willow-spec-sheet.pdf">Google · Willow</a> · <a href="https://blog.google/innovation-and-ai/models-and-research/quantum-computing/google-quantum-computer-mit/">Google Quantum AI · MIT</a> · <a href="https://news.mit.edu/2026/mit-site-google-quantum-computer-new-quantum-systems-laboratory-1209">MIT News · 2026</a></figcaption></figure>

<!-- lecture-page -->

## Distinguishing preparations with equal probabilities

<p><strong>Synthesis</strong>  Two optical settings give equal direct path probabilities. A transmon also gives equal populations after 10 and 30 ns. What operation before detection reveals each difference?</p>

<table><thead><tr><th>Experiment</th><th>Extra operation</th><th>Prediction</th></tr></thead><tbody><tr><td>Photon, shifts 0° and 180°</td><td>Recombine the paths</td><td>Certain detection at D0 and D1, respectively</td></tr><tr><td>Transmon, 10 and 30 ns</td><td>Continue for 10 ns at the same phase</td><td>20 and 40 ns total, giving 1 and 0</td></tr></tbody></table>

<h3>Reasoning</h3>

<ol><li>Check whether the environment acquires path information between preparation and readout.</li><li>Track the magnitudes and relative phases of amplitudes reaching the same outcome.</li><li>Add those amplitudes, then square the magnitude. Use that probability to predict records from fresh trials.</li></ol>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=mzi">Splitter and voltage</a> · <a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=rabi">Rabi oscillation</a>　　 Sources　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a> · <a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- ko -->

## 같은 50 대 50에서 다른 결과가 나올까?

<p>광자 한 개를 보내면 검출기 한 곳에서만 신호가 난다. 여러 번 반복하면 두 곳의 횟수는 거의 같다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/source-ko.svg' | relative_url }}" alt="같은 50 대 50에서 다른 결과가 나올까?" /></figure>

<p>동전으로 길을 정한 광자와 빔 분할기를 지난 광자를 구별하려면, 검출기를 어디에 놓아야 할까?</p>

<!-- lecture-page -->

## 첫 번째 실험의 규칙

<p>광원에서 광자를 하나 내보낸다. 두 출력의 검출기 D0, D1 중 신호가 난 곳을 기록한다. 그다음 광자를 새로 준비한다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/split-ko.svg' | relative_url }}" alt="첫 번째 실험의 규칙" /></figure>

<p><strong>가정</strong>  두 경로에 손실이 없고 검출기는 광자를 놓치지 않는다. 배경 신호도 없다. 따라서 매 시행의 기록은 0 또는 1 한 개다.</p>

<p>두 검출기가 함께 울리거나 둘 다 조용하다면 어떤 가정을 확인해야 할까?</p>

<figure class="qa-links"><figcaption>출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## 검출 횟수와 확률

<p><strong>문제</strong>  두 출력의 확률이 각각 50%라면 1억 회 중 정확히 5천만 회씩 나와야 할까?</p>

<p>독립 시행에서 D1이 울린 횟수를 K라고 하자. 매번 같은 확률 p로 검출되면 평균 횟수와 표준편차는 다음과 같다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>E</mi><mo stretchy="false">[</mo><mi>K</mi><mo stretchy="false">]</mo><mo>&#x0003D;</mo><mi>N</mi><mi>p</mi><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>&#x003C3;</mi><mi>K</mi></msub><mo>&#x0003D;</mo><msqrt><mrow><mi>N</mi><mi>p</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x02212;</mo><mi>p</mi><mo stretchy="false">&#x00029;</mo></mrow></msqrt></mrow></math></div>

<table><thead><tr><th>시행 수 N</th><th>평균 횟수</th><th>표준편차</th></tr></thead><tbody><tr><td>100</td><td>50</td><td>5</td></tr><tr><td>100,000,000</td><td>50,000,000</td><td>5,000</td></tr></tbody></table>

<p><strong>해설</strong>  횟수의 차이는 커질 수 있다. 비율의 표준편차는 5%p에서 0.005%p로 줄어든다. 각 시행의 결과가 이전 횟수를 보충해 주지는 않는다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=counts">광자 검출 횟수</a></figcaption></figure>

<!-- lecture-page -->

## 빔 분할기의 두 출구

<div class="lecture-columns"><div><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/splitter.jpg' | relative_url }}" alt="광학 마운트에 고정한 편광 빔 분할기" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Optical-beam-splitter_big.jpg">Geek3</a> · <a href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a> · 원본</figcaption></figure></div><div><p>사진 속 정육면체 안의 대각선이 두 프리즘의 경계다. 빛의 일부는 직진하고 일부는 옆으로 나갈 수 있다.</p><p>사진은 편광을 구분하는 제품이다. 이 강의의 실험에서는 정해진 입력에 대해 투과와 반사의 확률이 같은 무손실 분할기를 쓴다.</p><p>광자 하나를 검출하면 그 시행은 끝난다. 두 출구를 다시 합치려면 중간 검출기를 치워야 한다.</p></div></div>

<!-- lecture-page -->

## 두 경로로 한 큐비트 표현하기

<p>위쪽에만 광자를 넣은 상태를 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, 아래쪽에만 넣은 상태를 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>이라고 부르자. 괄호 안의 숫자는 이 실험에서 정한 경로 이름이다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/paths-ko.svg' | relative_url }}" alt="두 경로로 한 큐비트 표현하기" /></figure>

<p><strong>문제</strong>  아래쪽 길만 비췄다. 측정 전에 두 길을 바꾸는 거울을 넣으면 어떤 검출기가 울릴까?</p>

<p><strong>해설</strong>  거울이 두 경로를 맞바꾸므로 입력 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>은 출력 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>으로 간다. 이상적인 장치에서는 D0가 매번 울린다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## 광자 한 개가 언제나 한 큐비트일까?

<p>큐비트는 구별 가능한 두 기준 상태와 그 중첩을 쓸 수 있는 양자 정보 단위다. 몇 개의 입자를 썼는지만 세면 어떤 정보를 담았는지 알 수 없다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/rails-ko.svg' | relative_url }}" alt="광자 한 개가 언제나 한 큐비트일까?" /></figure>

<table><thead><tr><th>광자 하나가 쓸 수 있는 경로</th><th>상태 공간의 차원</th><th>가능한 부호화</th></tr></thead><tbody><tr><td>2</td><td>2</td><td>한 큐비트</td></tr><tr><td>3</td><td>3</td><td>세 상태를 쓰는 큐트릿 한 개</td></tr><tr><td>4</td><td>4</td><td>네 경로에 00, 01, 10, 11을 배정</td></tr></tbody></table>

<p>두 큐비트로 해석하려면 각 자리의 의미와 연산도 정해야 한다. 네 경로에 이름만 붙여서는 조작 방법이 정해지지 않는다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1805.04410">High-dimensional optical quantum logic</a></figcaption></figure>

<!-- lecture-page -->

## 광자 하나의 네 경로와 광자 두 개의 두 경로

<p>광자 한 개의 네 경로에 두 자리 이름을 붙였다. 비교 장치에서는 서로 구별되는 광자 A와 B가 각자 두 경로를 쓴다. 두 장치 모두 네 기준 상태가 있다.</p>

<table><thead><tr><th>조작 또는 사건</th><th>광자 한 개, 네 경로</th><th>광자 두 개, 각 두 경로</th></tr></thead><tbody><tr><td>두 번째 자리 반전</td><td>00↔01, 10↔11 경로 교환</td><td>B의 두 경로 교환</td></tr><tr><td>직접 판독</td><td>네 출구 중 한 곳의 신호</td><td>A와 B에서 한 곳씩 신호</td></tr><tr><td>광자 하나 손실</td><td>두 자리 모두 읽을 수 없다</td><td>다른 광자는 남을 수 있다</td></tr></tbody></table>

<p><strong>확장 비용</strong>  한 광자의 경로만으로 n자리를 표현하려면 가능한 문자열마다 경로가 하나씩 필요하다. 10자리면 1,024개다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mn>2</mn><mrow><mn>10</mn></mrow></msup><mo>&#x0003D;</mo><mn>1024</mn></mrow></math></div>

<p>두 광자에 정보를 나누면 멀리 떨어뜨릴 수 있지만 두 광자 사이의 조건부 연산이 어려워진다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1805.04410">High-dimensional optical quantum logic</a></figcaption></figure>

<!-- lecture-page -->

## 동전을 던진 뒤 광자를 보내는 장치

<p>실험 A에서는 동전이 앞면이면 위쪽, 뒷면이면 아래쪽에 광자를 넣는다. 실험 B에서는 입력 하나에 광자를 넣고 빔 분할기로 두 길을 준비한다.</p>

<table><thead><tr><th>질문</th><th>A · 동전</th><th>B · 이상적인 빔 분할기</th></tr></thead><tbody><tr><td>경로를 바로 측정하면?</td><td>각각 50%</td><td>각각 50%</td></tr><tr><td>준비 기록을 보면 출구를 알까?</td><td>동전 기록으로 예측 가능</td><td>입력 기록만으로는 예측 불가</td></tr><tr><td>경로를 다시 섞으면?</td><td>동전 결과별 확률을 평균</td><td>동일한 출구로 가는 진폭을 합산</td></tr></tbody></table>

<p><strong>검증할 생각</strong>  첫 측정 결과가 같아도 다음 조작에 대한 반응은 다를 수 있다. 두 번째 분할기를 넣고 출력을 비교하자.</p>

<p>두 실험은 매번 처음부터 시작한다. 검출한 광자를 다시 통과시키지 않는다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a> · <a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## 주기와 위상차

<p>줄넘기 줄 두 개를 같은 속도로 흔든다. 한 사람이 늦게 시작하면 같은 순간에도 줄의 높이와 움직이는 방향이 다르다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/wave-ko.svg' | relative_url }}" alt="주기와 위상차" /></figure>

<p><strong>문제</strong>  한 주기가 8초일 때 2초와 4초의 지연은 각각 몇 도일까?</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mrow><mo stretchy="true" fence="true" form="prefix">&#x0007C;</mo><mi>&#x00394;</mi><mi>&#x003D5;</mi><mo stretchy="true" fence="true" form="postfix">&#x0007C;</mo></mrow><mo>&#x0003D;</mo><msup><mn>360</mn><mo>&#x02218;</mo></msup><mfrac><mrow><mi>&#x00394;</mi><mi>t</mi></mrow><mrow><mi>T</mi></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mn>360</mn><mo>&#x02218;</mo></msup><mfrac><mrow><mn>2</mn></mrow><mrow><mn>8</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mn>90</mn><mo>&#x02218;</mo></msup><mo>&#x0002C;</mo><mspace width="2em" /><msup><mn>360</mn><mo>&#x02218;</mo></msup><mfrac><mrow><mn>4</mn></mrow><mrow><mn>8</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mn>180</mn><mo>&#x02218;</mo></msup></mrow></math></div>

<p>줄에서는 높이를 볼 수 있다. 광자 실험에서는 간섭 후의 검출 비율로 상대위상을 추론한다.</p>

<!-- lecture-page -->

## 두 스피커가 같은 자리를 향할 때

<p>같은 음을 내는 스피커 두 개를 놓고 마이크 하나로 공기 압력의 변화를 읽는다. 각 소리가 마이크에 도달할 때의 크기는 같다고 하자.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/arrows-ko.svg' | relative_url }}" alt="두 스피커가 같은 자리를 향할 때" /></figure>

<p>같은 방향의 두 기여는 보강되고, 위상이 180° 다르면 그 자리에서 상쇄된다. 다른 위치에서는 이동 거리가 달라져 소리가 들릴 수 있다.</p>

<p>광자에서도 방향을 가진 양을 더한다. 여기서 더하는 양은 특정 결과에 대한 <strong>확률진폭</strong>이다.</p>

<!-- lecture-page -->

## 확률진폭을 화살표로 읽기

<p>방향은 위상, 길이는 진폭의 크기다. 서로 구별할 수 없는 두 과정이 같은 출구에 이르면 먼저 화살표를 더한다. 합의 길이를 제곱하면 그 출구의 확률이다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>&#x003C8;</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mi>a</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002C;</mo><mspace width="1em" /><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>0</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>a</mi><msup><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>2</mn></msup><mo>&#x0002C;</mo><mtext>&#x000A0;</mtext><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>b</mi><msup><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>2</mn></msup></mrow></math></div>

<table><thead><tr><th>진폭 후보 (a, b)</th><th>0의 확률</th><th>1의 확률</th><th>합</th></tr></thead><tbody><tr><td>(1, 0)</td><td>1</td><td>0</td><td>1</td></tr><tr><td>(1/2, 1/2)</td><td>1/4</td><td>1/4</td><td>1/2</td></tr><tr><td>(1/√2, −1/√2)</td><td>1/2</td><td>1/2</td><td>1</td></tr></tbody></table>

<p><strong>퀴즈</strong>  두 길이 반반이면 진폭도 1/2일까? 둘째 줄은 합이 1/2이라 허용되지 않는다. 두 출구에 손실이 없으면 같은 길이 r은 아래 조건을 만족한다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>2</mn><msup><mi>r</mi><mn>2</mn></msup><mo>&#x0003D;</mo><mn>1</mn><mspace width="1em" /><mo>&#x021D2;</mo><mspace width="1em" /><mi>r</mi><mo>&#x0003D;</mo><mn>1</mn><mo>&#x0002F;</mo><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></math></div>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## 두 번째 분할기에서 경로 합치기

<p>광자 한 개가 첫 분할기에 들어간다. 두 거울이 경로를 꺾어 두 번째 분할기의 서로 다른 입구로 보낸다. 어느 길을 지났는지 남기는 장치는 없다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/mzi-ko.svg' | relative_url }}" alt="두 번째 분할기에서 경로 합치기" /></figure>

<p>두 거울이 주는 공통 위상은 생략한다. 두 길의 길이와 도착 시간, 편광을 맞춘다. 아래쪽 길의 위상만 전압으로 바꾼다.</p>

<p><strong>예측</strong>  두 길이 같다면 왜 양쪽 검출기에서 모두 보강되지 않을까?</p>

<figure class="qa-links"><figcaption>출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## 출구를 먼저 고르고 반사 횟수 세기

<p>대칭인 무손실 분할기에서 투과 T의 위상을 0°, 반사 R의 위상을 +90°로 택한다. 아래쪽의 추가 위상은 0°다. 한 경로는 분할기를 두 번 지나므로 진폭의 길이는 1/2이다.</p>

<table><thead><tr><th>출구</th><th>위쪽 경로</th><th>아래쪽 경로</th><th>두 기여의 위상차</th></tr></thead><tbody><tr><td>D0</td><td>R → T = 90°</td><td>T → R = 90°</td><td>0°</td></tr><tr><td>D1</td><td>R → R = 180°</td><td>T → T = 0°</td><td>180°</td></tr></tbody></table>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/ports-ko.svg' | relative_url }}" alt="출구를 먼저 고르고 반사 횟수 세기" /></figure>

<p>분할기에서 받는 위상까지 세면 D0에서는 두 화살표가 같은 방향, D1에서는 반대 방향이다. D0가 항상 울리는 이유가 여기서 나온다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## 반사에 90°를 배정한 이유

<p>두 입력을 똑같이 다루는 대칭 모형에서 투과와 반사의 크기는 각각 1/√2이다. 반사의 상대위상을 δ라고 놓고 두 분할기의 출력을 더해 보자.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>A</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup></mrow><mn>2</mn></mfrac><mo>&#x0003D;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mn>1</mn></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>A</mi><mn>1</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><msup><mi>e</mi><mrow><mn>2</mn><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mo>&#x0002B;</mo><mn>1</mn></mrow><mn>2</mn></mfrac><mo>&#x0003D;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup><mi>cos</mi><mi>&#x003B4;</mi></mrow></math></div>

<p>여기서 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003B4;</mi></mrow></msup></mrow></math>는 방향 δ인 단위 화살표다. D0에 이미 확률 1이 배정됐으므로 D1은 반드시 0이어야 한다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>cos</mi><mn>2</mn></msup><mi>&#x003B4;</mi><mo>&#x0003D;</mo><mn>1</mn><mspace width="1em" /><mo>&#x021D2;</mo><mspace width="1em" /><mi>&#x003B4;</mi><mo>&#x0003D;</mo><mi>&#x000B1;</mi><msup><mn>90</mn><mo>&#x02218;</mo></msup><mspace width="1em" /><mo stretchy="false">&#x00028;</mo><mrow><mi mathvariant="normal">m</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">d</mi></mrow><mtext>&#x000A0;</mtext><msup><mn>360</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<p><strong>반례</strong>  δ를 0° 또는 180°로 놓으면 두 검출기의 확률 합이 2가 된다. 다른 포트 위상 규약도 가능하되 장치 전체에 일관되게 적용해야 한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## 위상차에서 검출 확률까지

<p>아래쪽 경로만 φ만큼 더 돌린다. D0로 오는 두 화살표는 길이가 각각 1/2이고 사이각은 φ다. 공통 위상을 생략하면 다음과 같다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>A</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup></mrow><mn>2</mn></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup><mo stretchy="false">&#x00029;</mo><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>i</mi><mi>&#x003D5;</mi></mrow></msup><mo stretchy="false">&#x00029;</mo></mrow><mrow><mn>4</mn></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>2</mn><mo>&#x0002B;</mo><mn>2</mn><mi>cos</mi><mi>&#x003D5;</mi></mrow><mrow><mn>4</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mi>cos</mi><mn>2</mn></msup><mo stretchy="false">&#x00028;</mo><mi>&#x003D5;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<p>두 출구 외에 다른 길이 없으므로 나머지 확률은 D1으로 간다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>1</mn></msub><mo>&#x0003D;</mo><mn>1</mn><mo>&#x02212;</mo><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><msup><mi>sin</mi><mn>2</mn></msup><mo stretchy="false">&#x00028;</mo><mi>&#x003D5;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<table><thead><tr><th>추가 위상</th><th>D0</th><th>D1</th><th>해석</th></tr></thead><tbody><tr><td>0°</td><td>100%</td><td>0%</td><td>D0에서 보강</td></tr><tr><td>90°</td><td>50%</td><td>50%</td><td>두 화살표가 직각</td></tr><tr><td>180°</td><td>0%</td><td>100%</td><td>D1에서 보강</td></tr></tbody></table>

<figure class="qa-links"><figcaption>출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## 전압으로 한 출구의 확률 맞추기

<p><strong>문제</strong>  이 장치에서는 1 V마다 아래쪽 위상이 30° 증가한다. 0~6 V 범위에서 D1의 확률을 75%로 만들려면 전압을 얼마로 맞춰야 할까?</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/fringe-ko.svg' | relative_url }}" alt="전압으로 한 출구의 확률 맞추기" /></figure>

<p><strong>풀이</strong>  이 구간에서는 반각이 0°부터 90°까지 변한다. 사인의 값이 √3/2가 되는 반각은 60°다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>&#x003D5;</mi><mo>&#x0003D;</mo><mn>2</mn><mo stretchy="false">&#x00028;</mo><msup><mn>60</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msup><mn>120</mn><mo>&#x02218;</mo></msup><mo>&#x0002C;</mo><mspace width="1em" /><mi>V</mi><mo>&#x0003D;</mo><mn>120</mn><mo>&#x0002F;</mo><mn>30</mn><mo>&#x0003D;</mo><mn>4</mn><mtext>&#x000A0;</mtext><mi>&#x00056;</mi></mrow></math></div>

<p>D0의 확률은 25%다. 100회 중 정확히 25회가 보장되지는 않는다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=mzi">분할기와 전압</a></figcaption></figure>

<!-- lecture-page -->

## 두 번째 분할기를 빼면

<p><strong>문제</strong>  첫 분할기에서 위쪽 경로는 반사로 90°를 얻었다. 아래쪽에 2 V를 걸어 60°를 더했다. 두 검출기를 경로 끝에 직접 놓으면 확률이 달라질까?</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/direct-ko.svg' | relative_url }}" alt="두 번째 분할기를 빼면" /></figure>

<p><strong>풀이</strong>  두 경로의 위상차는 30°다. 그러나 한 검출기에 도달하는 경로는 하나뿐이다. 각 진폭의 길이는 그대로다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mrow><mi mathvariant="normal">u</mi><mi mathvariant="normal">p</mi><mi mathvariant="normal">p</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi></mrow><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mi>P</mi><mo stretchy="false">&#x00028;</mo><mrow><mi mathvariant="normal">l</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">w</mi><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi></mrow><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x0002F;</mo><msqrt><mrow><mn>2</mn></mrow></msqrt><msup><mo stretchy="false">&#x00029;</mo><mn>2</mn></msup><mo>&#x0003D;</mo><mn>1</mn><mo>&#x0002F;</mo><mn>2</mn></mrow></math></div>

<p>다시 합치면 분할기 자체의 위상도 포함한다. D1의 확률은 sin²(60°/2) = 25%다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=mzi">분할기와 전압</a></figcaption></figure>

<!-- lecture-page -->

## 동전과 중첩을 가르는 실험

<p>추가 위상은 0°다. 측정 전에 두 번째 분할기를 넣어 본다. 동전을 쓴 장치에서는 매 시행 한쪽 길만 채워진다.</p>

<table><thead><tr><th>준비</th><th>경로를 직접 읽기</th><th>다시 합쳐 D0 읽기</th></tr></thead><tbody><tr><td>공정한 동전</td><td>각각 1/2</td><td>어느 길에서 와도 1/2</td></tr><tr><td>위상이 유지된 중첩</td><td>각각 1/2</td><td>두 기여가 보강되어 1</td></tr></tbody></table>

<h3>동전으로 준비했을 때</h3>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x000D7;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x000D7;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<h3>위상을 유지했을 때</h3>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mn>0</mn></msub><mo>&#x0003D;</mo><msup><mrow><mo stretchy="true" fence="true" form="prefix">&#x0007C;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="true" fence="true" form="postfix">&#x0007C;</mo></mrow><mn>2</mn></msup><mo>&#x0003D;</mo><mn>1</mn></mrow></math></div>

<p>한 번 D0가 울리는 사건은 두 모형에서 모두 가능하다. 새로 준비한 시행을 반복해 예측을 비교한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a></figcaption></figure>

<!-- lecture-page -->

## 회로의 두 에너지 상태로 옮겨 가기

<p>광학 장치에서는 두 경로에 0과 1을 배정했다. 이번에는 칩 위의 한 회로가 갖는 바닥상태와 첫 들뜬상태에 같은 이름을 붙인다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/chip-ko.svg' | relative_url }}" alt="회로의 두 에너지 상태로 옮겨 가기" /></figure>

<p><strong>실험 순서</strong>  바닥상태를 준비한다. 제어선에 마이크로파 펄스를 보낸다. 제어가 끝나면 별도의 판독 신호로 어느 상태가 나오는지 읽는다.</p>

<p><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>은 회로 하나가 들뜬 상태다. 이 과정에서 큐비트 수는 한 개로 유지된다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 냉동기와 칩의 크기가 다른 이유

<div class="lecture-columns"><div><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/fridge.jpg' | relative_url }}" alt="희석 냉동기의 온도별 금속판과 배선" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Dilution_Refrigerator_(39016294284).jpg">UCL Mathematical &amp; Physical Sciences</a> · <a href="https://creativecommons.org/licenses/by/2.0/">CC BY 2.0</a> · 원본</figcaption></figure></div><div><p>여러 금속판은 서로 다른 온도 단계를 이룬다. 제어선과 판독선은 각 단계에서 열을 방출하며 차가운 쪽으로 이어진다.</p><p>따뜻할수록 열 때문에 회로가 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에 있을 확률이 커진다. 알려진 입력 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>을 준비하기가 어려워진다.</p><p>예를 들어 5.2 GHz 간격은 온도 단위로 약 0.25 K다. 실제 들뜸은 냉동기 온도 외에 제어선 잡음에도 영향을 받는다.</p></div></div>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 축전기와 코일 사이의 에너지 교환

<p>축전기 C를 충전한 뒤 코일 L에 연결한다. 축전기의 전기장에 저장된 에너지가 전류를 만들고 코일 주위의 자기장으로 옮겨 간다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/lc-ko.svg' | relative_url }}" alt="축전기와 코일 사이의 에너지 교환" /></figure>

<p>축전기의 전압이 0이 되어도 코일의 전류는 순간적으로 멈추지 않는다. 같은 방향의 전류가 축전기를 반대 극성으로 충전한다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>E</mi><mi>C</mi></msub><mo>&#x0003D;</mo><mfrac><mrow><mi>C</mi><msup><mi>V</mi><mn>2</mn></msup></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>E</mi><mi>L</mi></msub><mo>&#x0003D;</mo><mfrac><mrow><mi>L</mi><msup><mi>I</mi><mn>2</mn></msup></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><msub><mi>E</mi><mi>C</mi></msub><mo>&#x0002B;</mo><msub><mi>E</mi><mi>L</mi></msub><mo>&#x0003D;</mo><mi>E</mi></mrow></math></div>

<p><strong>손실 없는 예</strong>  총 100 J 중 축전기에 30 J가 남았다면 코일에는 70 J가 있다. 이 수치는 거시적인 회로의 산수 예제다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 똑같은 간격의 사다리가 불편한 이유

<p>회로가 에너지를 주고받을 수 있는 간격을 계단 높이에 비유해 보자. 마이크로파의 주파수 f가 두 준위의 간격에 맞으면 그 전이가 강하게 일어난다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>E</mi><mi>j</mi></msub><mo>&#x02212;</mo><msub><mi>E</mi><mi>i</mi></msub><mo>&#x0003D;</mo><mi>h</mi><msub><mi>f</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow></math></div>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/levels-ko.svg' | relative_url }}" alt="똑같은 간격의 사다리가 불편한 이유" /></figure>

<p>이상적인 LC 진동자는 이웃한 간격이 모두 같다. <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>과 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>만 쓰고 싶어도 같은 구동이 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 |2⟩로 가는 전이까지 자극할 수 있다.</p>

<p><strong>설계 목표</strong>  두 전이의 주파수를 구별할 만큼 간격을 다르게 만든다. h는 에너지와 주파수를 연결하는 플랑크 상수다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 얇은 절연막이 바꾸는 것

<p>두 초전도 전극 사이에 아주 얇은 절연막을 둔 구조가 조지프슨 접합이다. 전자쌍은 양자 터널링을 통해 장벽을 건널 수 있다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/junction-ko.svg' | relative_url }}" alt="얇은 절연막이 바꾸는 것" /></figure>

<p>같은 재료에서 막이 두꺼워지면 터널링이 약해진다. 접합을 통과하는 초전류는 양쪽 초전도 상태의 위상차 δ에 따라 달라진다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>I</mi><mo>&#x0003D;</mo><msub><mi>I</mi><mi>c</mi></msub><mi>sin</mi><mi>&#x003B4;</mi></mrow></math></div>

<p>이 비선형 관계가 트랜스몬의 준위 간격을 달라지게 한다. 접합의 δ와 한 큐비트의 두 진폭 사이의 상대위상은 서로 다른 물리량이다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 초전류가 0이면 터널링도 멈췄을까?

<p><strong>문제</strong>  최대 초전류가 100 nA인 이상적인 접합에서 왼쪽 위상에서 오른쪽 위상을 뺀 값을 δ로 정의한다. 어느 조건에서 최대 양의 전류를 얻을까?</p>

<table><thead><tr><th>왼쪽</th><th>오른쪽</th><th>차이 δ</th><th>계산한 순초전류</th></tr></thead><tbody><tr><td>90°</td><td>0°</td><td>90°</td><td>100 × 1 = +100 nA</td></tr><tr><td>120°</td><td>30°</td><td>90°</td><td>100 × 1 = +100 nA</td></tr><tr><td>180°</td><td>0°</td><td>180°</td><td>100 × 0 = 0 nA</td></tr><tr><td>0°</td><td>90°</td><td>−90°</td><td>100 × (−1) = −100 nA</td></tr></tbody></table>

<p><strong>해설</strong>  두 위상에 같은 각도를 더해도 차이는 유지된다. δ가 180°일 때 순초전류는 0이지만 접합의 터널링 결합은 여전히 존재한다.</p>

<p><strong>한 번만 읽을 수 있다면</strong>  위상차를 90°로 고정하면 측정한 전류가 바로 이 모형의 임계전류다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=junction">접합 위상차</a>　　 출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 주파수와 펄스 길이는 무엇을 정할까?

<p>한 트랜스몬의 전이 주파수를 5.2 GHz와 4.6 GHz로 정한 예다. 원하는 전이에 주파수를 맞춘 뒤 세기와 시간을 조절한다.</p>

<table><thead><tr><th>조절값</th><th>역할</th><th>예시</th></tr></thead><tbody><tr><td>주파수</td><td>공명하는 전이 선택</td><td>5.2 GHz에서 0↔1</td></tr><tr><td>세기</td><td>회전 속도 조절</td><td>같은 시간에 더 큰 회전</td></tr><tr><td>길이</td><td>회전을 멈출 시점 선택</td><td>10 ns와 20 ns 비교</td></tr><tr><td>위상</td><td>회전축 선택</td><td>같은 길이로 다른 중첩 준비</td></tr></tbody></table>

<p>4.6 GHz에 맞춘 구동은 이미 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에 있는 성분을 |2⟩로 보낼 수 있다. 강하고 짧은 펄스는 넓은 주파수 대역을 포함해 계산 공간 밖으로 샐 수 있다.</p>

<p><strong>가정</strong>  다음 실험에서는 누설과 잡음을 무시하고 한 가지 세기로 공명 구동한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 20 ns 뒤에 구동을 계속하면

<p>매번 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>으로 시작한다. 5.2 GHz의 같은 세기에서 구동 시간 t만 바꾸고 끝에 한 번 읽는다. 처음으로 1이 확실한 시각을 20 ns로 맞췄다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/rabi-ko.svg' | relative_url }}" alt="20 ns 뒤에 구동을 계속하면" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msup><mi>sin</mi><mn>2</mn></msup><mspace width="negativethinmathspace" /><mrow><mo stretchy="true" fence="true" form="prefix">&#x00028;</mo><mfrac><mrow><mi>&#x003C0;</mi><mi>t</mi></mrow><mrow><mn>40</mn><mspace width="0.167em" /><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">s</mi></mrow></mrow></mfrac><mo stretchy="true" fence="true" form="postfix">&#x00029;</mo></mrow></mrow></math></div>

<p>10 ns에는 반반, 20 ns에는 1, 30 ns에는 다시 반반, 40 ns에는 0이다. 이렇게 들뜰 확률이 주기적으로 오르내리는 현상을 라비 진동이라고 한다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=rabi">라비 진동</a>　　 출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 왜 마이크로파를 계속 줘도 다시 내려올까?

<p>그네를 밀 때는 움직임과 힘의 타이밍에 따라 에너지를 주거나 빼앗을 수 있다. 공명 구동도 두 방향으로 전이를 일으킨다. 다만 큐비트를 읽으면 두 에너지 중 하나를 얻는다.</p>

<p>실수 진폭을 쓰도록 구동 위상을 정한다. 공명 구동이 짧은 시간마다 같은 각도만큼 진폭 쌍을 돌린다고 하자. 각도 α는 구동 시간에 비례한다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mi>a</mi><mo>&#x0002C;</mo><mi>b</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo stretchy="false">&#x00028;</mo><mi>cos</mi><mi>&#x003B1;</mi><mo>&#x0002C;</mo><mi>sin</mi><mi>&#x003B1;</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0002C;</mo><mspace width="2em" /><mi>&#x003B1;</mi><mo>&#x0003D;</mo><mi>&#x003C0;</mi><mi>t</mi><mo>&#x0002F;</mo><mo stretchy="false">&#x00028;</mo><mn>40</mn><mspace width="0.167em" /><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">s</mi></mrow><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<table><thead><tr><th>시간</th><th>진폭 (a, b)</th><th>들뜬 확률</th></tr></thead><tbody><tr><td>10 ns</td><td>(+1/√2, +1/√2)</td><td>1/2</td></tr><tr><td>20 ns</td><td>(0, +1)</td><td>1</td></tr><tr><td>30 ns</td><td>(−1/√2, +1/√2)</td><td>1/2</td></tr><tr><td>40 ns</td><td>(−1, 0)</td><td>0</td></tr></tbody></table>

<p>10 ns와 30 ns는 확률이 같아도 두 성분의 상대위상이 180° 다르다. 40 ns의 공통 부호는 단독 측정에 영향을 주지 않는다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a> · <a href="https://arxiv.org/abs/2109.09648">Stevens et al. · Energetics of a single qubit gate</a></figcaption></figure>

<!-- lecture-page -->

## 중첩은 절반만큼 들뜬 상태일까?

<p><strong>질문</strong>  10 ns 구동 뒤 에너지를 측정한다. 에너지 간격의 절반이 매번 나올까? 바닥 에너지를 0으로 놓고 간격을 ΔE라고 하자.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/energy-ko.svg' | relative_url }}" alt="중첩은 절반만큼 들뜬 상태일까?" /></figure>

<p><strong>해설</strong>  측정 한 번에는 0 또는 ΔE가 나온다. 같은 준비를 반복한 결과의 평균은 두 값에 각각의 확률을 곱해 더한 값이다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>&#x027E8;</mi><mi>E</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="false">&#x00028;</mo><mn>0</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mi>&#x00394;</mi><mi>E</mi><mo>&#x0003D;</mo><mfrac><mrow><mi>&#x00394;</mi><mi>E</mi></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<p>상대위상이 정해진 중첩과 동전으로 두 에너지를 골라 준비한 경우는 평균이 같다. 추가 펄스를 주면 둘을 구별할 수 있다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/2109.09648">Stevens et al. · Energetics of a single qubit gate</a></figcaption></figure>

<!-- lecture-page -->

## 한 번의 판독과 에너지 보존

<p>큐비트만 둘러싼 경계를 그리면 구동선으로 에너지가 드나든다. 계의 경계를 신호원과 장, 측정 장치, 주변 환경까지 넓혀야 에너지 수지를 맞출 수 있다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>E</mi><mn>1</mn></msub><mo>&#x02212;</mo><msub><mi>E</mi><mn>0</mn></msub><mo>&#x0003D;</mo><mi>h</mi><mi>f</mi><mo>&#x02248;</mo><mo stretchy="false">&#x00028;</mo><mn>6.626</mn><mo>&#x000D7;</mo><msup><mn>10</mn><mrow><mo>&#x02212;</mo><mn>34</mn></mrow></msup><mo stretchy="false">&#x00029;</mo><mo stretchy="false">&#x00028;</mo><mn>5.2</mn><mo>&#x000D7;</mo><msup><mn>10</mn><mn>9</mn></msup><mo stretchy="false">&#x00029;</mo><mtext>&#x000A0;</mtext><mi>&#x0004A;</mi></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>&#x00394;</mi><mi>E</mi><mo>&#x02248;</mo><mn>3.45</mn><mo>&#x000D7;</mo><msup><mn>10</mn><mrow><mo>&#x02212;</mo><mn>24</mn></mrow></msup><mtext>&#x000A0;</mtext><mi>&#x0004A;</mi></mrow></math></div>

<table><thead><tr><th>구동 시간</th><th>큐비트 평균 에너지 증가</th><th>에너지 흐름</th></tr></thead><tbody><tr><td>10 ns</td><td>ΔE/2</td><td>평균적으로 큐비트가 얻음</td></tr><tr><td>20 ns</td><td>ΔE</td><td>첫 완전 반전</td></tr><tr><td>40 ns</td><td>0</td><td>이상적 구동에서 다시 장으로 반환</td></tr></tbody></table>

<p>처음과 끝에 바닥상태를 확인했다면 순에너지 변화는 0이다. 중간에 에너지를 전혀 교환하지 않았다고 결론낼 수는 없다. 최종 판독 한 번으로 중간의 교환 내역을 복원할 수 없기 때문이다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/2109.09648">Stevens et al. · Energetics of a single qubit gate</a></figcaption></figure>

<!-- lecture-page -->

## 40 ns에 측정하는 두 실험

<p><strong>문제</strong>  두 실험 모두 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 시작하고 40 ns에 처음 측정한다. 실험 A는 20 ns만 구동하고 20 ns 기다린다. 실험 B는 40 ns 내내 구동한다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/wait-ko.svg' | relative_url }}" alt="40 ns에 측정하는 두 실험" /></figure>

<p><strong>흔한 예상</strong>  A에서는 기다리는 동안 0과 1이 반반으로 섞일까?</p>

<p><strong>풀이</strong>  이완이 없다면 구동을 끈 뒤 에너지 점유 확률은 그대로다. A는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 멈춰 1이 100%다. B는 한 주기를 돌아 0이 100%다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=rabi">라비 진동</a></figcaption></figure>

<!-- lecture-page -->

## 공진기로 읽는 한 번의 결과

<p>제어 펄스를 끄고 판독선에 약한 7.000 GHz 신호를 넣는다. 결합된 큐비트 상태에 따라 공진기 응답이 달라진다. 기준 신호와 비교해 위상차를 읽는다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/probe-ko.svg' | relative_url }}" alt="공진기로 읽는 한 번의 결과" /></figure>

<table><thead><tr><th>준비 상태</th><th>공진 주파수</th><th>보정한 응답 위상</th><th>판독값</th></tr></thead><tbody><tr><td>0</td><td>7.001 GHz</td><td>+45°</td><td>0</td></tr><tr><td>1</td><td>6.999 GHz</td><td>−45°</td><td>1</td></tr></tbody></table>

<p>이 수치는 한 장치의 보정 예다. 실제 단일 판독에서는 잡음이 섞인 신호를 두 집단 중 하나로 분류한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 평균 위상과 즉시 반복 판독

<p><strong>문제</strong>  10 ns 구동 뒤 +45°와 −45°가 반반 나온다. 한 번 읽어도 평균 0°가 나올까? 첫 결과가 −45°라면 같은 큐비트를 곧바로 다시 읽을 때는 어떨까?</p>

<table><thead><tr><th>절차</th><th>모형이 예측하는 기록</th><th>이유</th></tr></thead><tbody><tr><td>매번 새로 준비</td><td>두 부호가 반반</td><td>매 시행 같은 중첩</td></tr><tr><td>한 번 읽기</td><td>두 값 중 하나</td><td>단일 분류 결과</td></tr><tr><td>−45° 직후 다시 읽기</td><td>−45°가 100%</td><td>첫 판독 후 1 유지</td></tr></tbody></table>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mo>&#x0002B;</mo><msup><mn>45</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0002B;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><msup><mn>45</mn><mo>&#x02218;</mo></msup><mo stretchy="false">&#x00029;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><msup><mn>0</mn><mo>&#x02218;</mo></msup></mrow></math></div>

<p>위 식은 보정된 두 위상값의 산술평균이다. 반복 판독에는 상태를 보존하는 이상적인 측정, 무시할 수 있는 이완과 판독 오류를 가정했다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

<!-- lecture-page -->

## 실제 장비의 사양서를 읽을 때

<p><strong>사례</strong>  MIT가 도입할 구글 양자컴퓨터에 기존 칩의 성능 숫자를 그대로 쓸 수 있을까? 발표 날짜와 측정 대상을 먼저 확인한다.</p>

<table><thead><tr><th>출처</th><th>확인할 수 있는 사실</th><th>해석의 범위</th></tr></thead><tbody><tr><td>2024년 Willow 사양서</td><td>물리 큐비트 105개</td><td>Willow의 칩 구성</td></tr><tr><td>오류정정 실험용 Chip 1</td><td>평균 CZ 오류율 0.33%, 평균 이완 시간 68 μs</td><td>해당 실험의 평균</td></tr><tr><td>2026년 12월 MIT 발표</td><td>2028년 사용을 목표로 새 연구실에 설치 예정</td><td>향후 공급할 시스템에 대한 계획</td></tr></tbody></table>

<p>구글이 개발하는 초전도 방식에서는 냉각, 마이크로파 제어, 판독이 모두 필요하다. 설치 모델과 성능은 해당 장비의 사양이 발표됐을 때 판단한다.</p>

<p><strong>확인 질문</strong>  0.33%를 한 회로 전체의 오류율로 읽어도 될까? 이 값은 특정 조건의 두 큐비트 게이트 평균이다. 회로 길이와 판독 오류 등은 따로 고려한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantumai.google/site-assets/downloads/willow-spec-sheet.pdf">Google · Willow</a> · <a href="https://blog.google/innovation-and-ai/models-and-research/quantum-computing/google-quantum-computer-mit/">Google Quantum AI · MIT</a> · <a href="https://news.mit.edu/2026/mit-site-google-quantum-computer-new-quantum-systems-laboratory-1209">MIT News · 2026</a></figcaption></figure>

<!-- lecture-page -->

## 두 장치에서 같은 확률을 구별하는 법

<p><strong>종합 문제</strong>  광자 경로를 직접 읽으면 두 설정 모두 반반이다. 트랜스몬에서도 10 ns와 30 ns 구동 직후의 확률이 같다. 측정 전에 어떤 조작을 더해야 차이가 보일까?</p>

<table><thead><tr><th>실험</th><th>추가 조작</th><th>예측</th></tr></thead><tbody><tr><td>광자, 추가 위상 0°와 180°</td><td>두 길을 분할기에서 합침</td><td>각각 D0와 D1에서 확실히 검출</td></tr><tr><td>트랜스몬, 10 ns와 30 ns</td><td>같은 위상으로 10 ns 연속 구동</td><td>총 20 ns와 40 ns, 각각 1과 0</td></tr></tbody></table>

<h3>판단 순서</h3>

<ol><li>처음 준비와 마지막 측정 사이에 환경에 경로 정보가 남는지 확인한다.</li><li>같은 결과에 도달하는 진폭들의 크기와 상대위상을 추적한다.</li><li>그 진폭을 더한 뒤 크기를 제곱한다. 이때의 확률로 새 시행의 기록을 예측한다.</li></ol>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=mzi">분할기와 전압</a> · <a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=rabi">라비 진동</a>　　 출처　<a href="https://faculty.csbsju.edu/frioux/two-slit/MZI-Superposition.pdf">F. Rioux · Mach–Zehnder</a> · <a href="https://arxiv.org/abs/1904.06560">Krantz et al. · Superconducting qubits</a></figcaption></figure>

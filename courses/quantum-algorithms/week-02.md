---
layout: course-note
title: Week 2 · From ions and neutral atoms to quantum circuits
title_ko: 2주차 · 이온과 중성원자에서 양자회로까지
course_id: quantum-algorithms
permalink: /courses/quantum-algorithms/week-02/
description: Interpret a fluorescence image and calculate how phase and entanglement affect a two-qubit circuit.
description_ko: 형광 사진 한 장에 담긴 정보를 해석하고, 두 큐비트의 위상과 얽힘이 회로의 출력에 미치는 영향을 계산한다.
material_label: Week 2
material_label_ko: 2주차
updated: '2026-12-31'
pdf_en: /assets/courses/quantum-algorithms/week-02-en.pdf
pdf_ko: /assets/courses/quantum-algorithms/week-02-ko.pdf
korean_metadata:
  title: 2주차 · 이온과 중성원자에서 양자회로까지
  description: 형광 사진 한 장에 담긴 정보를 해석하고, 두 큐비트의 위상과 얽힘이 회로의 출력에 미치는 영향을 계산한다.
practice_note: /courses/quantum-algorithms/week-02-practice/
---

## What does one bright spot tell us?

<p>Two calcium ions sit in a trap in front of a camera. After a control sequence, one exposure shows a bright spot only on the left.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/camera-en.svg' | relative_url }}" alt="What does one bright spot tell us?" /></figure>

<p>Has the right ion disappeared? What information would be lost if we added up the photon counts without resolving the positions?</p>

<!-- lecture-page -->

## Three ways to get the same image

<p>To interpret a dark site as 1, first identify the trapped particle and the light used during readout.</p>

<table><thead><tr><th>Device</th><th>Illumination</th><th>One possible reason for darkness</th></tr></thead><tbody><tr><td>Calcium ion</td><td>One internal state fluoresces</td><td>Ion present in a dark state</td></tr><tr><td>Neutral atom array</td><td>Image site occupancy</td><td>No atom was loaded</td></tr><tr><td>State-selective neutral readout</td><td>Remove one state before imaging</td><td>An atom in that state was expelled</td></tr></tbody></table>

<h3>From an image to a circuit</h3>

<ol><li>Identify the trap and the control mechanism separately.</li><li>Track how light changes amplitudes and calculate the probabilities of fluorescence records.</li><li>Connect an interaction between particles to its circuit symbol.</li></ol>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## The electrodes of an ion trap

<div class="lecture-columns"><div><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/trap.jpg' | relative_url }}" alt="A segmented trap for storing and transporting ions" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Ion_Trap_(5941039382).jpg">J. Amini / NIST</a> · <a href="https://www.nist.gov/copyrights-disclaimers">Public domain (US)</a> · Unmodified</figcaption></figure><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/chip.jpg' | relative_url }}" alt="Electrodes with the site of a beryllium ion marked" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Ion_Trap_(6099414213).jpg">NIST</a> · <a href="https://www.nist.gov/copyrights-disclaimers">Public domain (US)</a> · Unmodified</figcaption></figure></div><div><p>An ion is an electrically charged atom. Voltages on small electrodes confine an ion in vacuum just above the chip.</p><p>The upper trap has zones for holding and moving ions. The red dot on the lower chip marks the position of a beryllium ion.</p><p>We can isolate the role of the electric field by looking at a simpler cross section of four rods.</p></div></div>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a></figcaption></figure>

<!-- lecture-page -->

## Focusing in one direction, defocusing in the other

<p>Place a positive ion just to the right of center. With negative electrodes on both sides, the nearer right electrode pulls harder.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/saddle-en.svg' | relative_url }}" alt="Focusing in one direction, defocusing in the other" /></figure>

<p><strong>Question</strong>  If the voltages switch while the ion is moving right, do its position and velocity reverse instantly?</p>

<p><strong>Answer</strong>  The force reverses. Velocity is continuous, so the ion continues to the right briefly while slowing down.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a></figcaption></figure>

<!-- lecture-page -->

## What stays on between pulses?

<p>At suitable voltages and frequencies, alternating the focusing directions quickly confines the ion near the center with a small rapid motion. Separate electrodes confine the axial direction.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/timing-en.svg' | relative_url }}" alt="What stays on between pulses?" /></figure>

<p>The trapping voltage stays on between control and readout. The ion remains confined when the 729 nm control light turns off and the 397 nm readout and auxiliary beams turn on.</p>

<p><strong>Distinction</strong>  Electrodes confine position. Resonant light changes the internal state.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a> · <a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## Two internal states of a calcium ion

<p>A calcium-40 ion with a single positive charge has 19 electrons. Select one state from each of the 4S₁/₂ and 3D₅/₂ levels. The charge remains +1 in either state.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/ca-en.svg' | relative_url }}" alt="Two internal states of a calcium ion" /></figure>

<p>A resonant 729 nm beam couples the qubit states. During readout, <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> can absorb 397 nm light. An 866 nm auxiliary beam returns population from a leakage level to the fluorescence cycle.</p>

<p>Assume that <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> survives throughout the readout interval and scatters negligible light.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a> · <a href="https://arxiv.org/abs/2106.14059">Dutta et al. · Ion control</a></figcaption></figure>

<!-- lecture-page -->

## What counts as one fluorescence measurement?

<p>Prepare the ion afresh and count photons for 420 μs. In this example at least six counts mean bright 0, while five or fewer mean dark 1.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/counts-en.svg' | relative_url }}" alt="What counts as one fluorescence measurement?" /></figure>

<p><strong>Question</strong>  For an equal superposition, does every photon start a fresh 50–50 draw?</p>

<p><strong>Answer</strong>  Many signals in one window come from the same ion. Once it enters the bright cycle, it can scatter repeatedly. A fresh preparation starts a new independent trial.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## A first photon at 1.2 time units

<p>Suppose a bright ion emits one photon per time unit on average, a dark ion emits none, there is no background, and every photon is detected.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/first-en.svg' | relative_url }}" alt="A first photon at 1.2 time units" /></figure>

<p>Start in (<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> + <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>)/√2. Both terms survive until the first photon. Once it is detected at 1.2 units, only the bright term is consistent with the record.</p>

<p>The 1.2 is dimensionless. Real detectors can miss photons, so the first detected photon need not be the first one emitted.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=dark">No emission and first photon</a>　　 Sources　<a href="https://arxiv.org/abs/quant-ph/9702007">Plenio &amp; Knight · Quantum jumps</a> · <a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## Amplitudes conditioned on silence

<p>With the probe on, the Poisson probability of no emission in t units is <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi></mrow></msup></mrow></math> for bright and 1 for dark.</p>

<p>Multiply the bright amplitude by the square root <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi><mo>&#x0002F;</mo><mn>2</mn></mrow></msup></mrow></math>. Rescale so the squared magnitudes add to 1.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><msub><mi>&#x003C8;</mi><mrow><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">o</mi></mrow></mrow></msub><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi><mo>&#x0002F;</mo><mn>2</mn></mrow></msup><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi></mrow></msup></mrow></msqrt></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x02223;</mo><mn>0</mn><mtext>&#x000A0;</mtext><mrow><mi mathvariant="normal">p</mi><mi mathvariant="normal">h</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">t</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">s</mi></mrow><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi></mrow></msup></mrow></mfrac></mrow></math></div>

<table><thead><tr><th>Time elapsed</th><th>Dark probability given no photons</th></tr></thead><tbody><tr><td>1.2</td><td>76.9%</td></tr><tr><td>3</td><td>95.3%</td></tr></tbody></table>

<p>Silence gradually shifts the conditional state toward dark. The records share no fixed collapse time.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=dark">No emission and first photon</a>　　 Sources　<a href="https://arxiv.org/abs/quant-ph/9702007">Plenio &amp; Knight · Quantum jumps</a></figcaption></figure>

<!-- lecture-page -->

## Silence with and without a probe

<p><strong>Question</strong>  No photons were recorded for three units. Does that observation alone give a 95.3% probability of dark?</p>

<table><thead><tr><th>Conditions</th><th>Silence if bright</th><th>Inference</th></tr></thead><tbody><tr><td>Probe off</td><td>1</td><td>No information distinguishing the components</td></tr><tr><td>Probe on, perfect detection</td><td>About 0.050</td><td>Conditional state shifts toward dark</td></tr><tr><td>Probe on, missed photons</td><td>Greater than with perfect detection</td><td>Emission may have escaped detection</td></tr></tbody></table>

<p><strong>Answer</strong>  With no probe or other interaction, the populations stay equal. With a probe, the two states differ in their ability to emit.</p>

<p>Even behind a covered detector, an escaped photon can carry state information and reduce interference. The time a person looks at the display does not define the measurement.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/quant-ph/9702007">Plenio &amp; Knight · Quantum jumps</a></figcaption></figure>

<!-- lecture-page -->

## What the total count misses

<p>Write the left ion A first and the right ion B second. For illustration fix a bright count at 23 and a dark count at 1. Real counts fluctuate.</p>

<table><thead><tr><th>AB</th><th>Count at A</th><th>Count at B</th><th>Total</th></tr></thead><tbody><tr><td>00</td><td>23</td><td>23</td><td>46</td></tr><tr><td>01</td><td>23</td><td>1</td><td>24</td></tr><tr><td>10</td><td>1</td><td>23</td><td>24</td></tr><tr><td>11</td><td>1</td><td>1</td><td>2</td></tr></tbody></table>

<p><strong>Question</strong>  The input is either 01 or 10. How can a detector that reports only a total distinguish them?</p>

<p><strong>Solution</strong>  Flip only A before the first measurement. Then 01 becomes 11 with two counts, while 10 becomes 00 with 46. This requires selective control of A.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## Why one pulse gives two signs

<p>Set the first inversion at 4 μs. Call the half-length 2 μs pulse R. Set the phase for a counterclockwise turn in the real-amplitude plane.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/rotate-en.svg' | relative_url }}" alt="Why one pulse gives two signs" /></figure>

<p>The arrow starting at <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> turns from 0° to 45°. The arrow starting at <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> turns from 90° to 135°. Only the second has a negative horizontal coordinate.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>R</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><mi>R</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=pulse">Two rotation angles</a>　　 Sources　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a></figcaption></figure>

<!-- lecture-page -->

## A 90° pulse and a 45° arrow

<p>Two pictures describe the same operation. The real-amplitude plane uses the coefficients as coordinates. The Bloch sphere represents the physical state of one qubit.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>R</mi><mi>y</mi></msub><mo stretchy="false">&#x00028;</mo><mi>&#x003B8;</mi><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mi>cos</mi><mo stretchy="false">&#x00028;</mo><mi>&#x003B8;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>sin</mi><mo stretchy="false">&#x00028;</mo><mi>&#x003B8;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<table><thead><tr><th>Duration</th><th>Bloch angle θ</th><th>Amplitude angle θ/2</th><th>Result from input 0</th></tr></thead><tbody><tr><td>2 μs</td><td>90°</td><td>45°</td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td>4 μs</td><td>180°</td><td>90°</td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td>8 μs</td><td>360°</td><td>180°</td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td>16 μs</td><td>720°</td><td>360°</td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>At a 90° rotation the coefficients are cos 45° and sin 45°. Both equal 1/√2, giving probability 1/2 for each outcome.</p>

<p><strong>Note</strong>  <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> denotes an equal superposition with positive coefficients. The rotation angle and the phase difference between components describe different properties.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=pulse">Two rotation angles</a>　　 Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## Which amplitude acquired 180°?

<p>Reverse both arrows and the angle between them is unchanged. Reverse just one and their relative angle changes by 180°.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/signs-en.svg' | relative_url }}" alt="Which amplitude acquired 180°?" /></figure>

<p><strong>Global phase</strong>  Multiplying both coefficients by −1 gives the same sign change to every later amplitude. Their squared magnitudes agree. For the isolated qubit, the 8 and 16 μs results are indistinguishable.</p>

<p><strong>Relative phase</strong>  Flipping one term exchanges <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. The same later pulse can now produce different outcomes.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## Changing phase without moving the laser

<p>Change a number stored in the controller. In one implementation a direct digital synthesizer (DDS) generates a radio signal. An acousto-optic modulator (AOM) uses it to control diffracted light.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/dds-en.svg' | relative_url }}" alt="Changing phase without moving the laser" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>V</mi><mo stretchy="false">&#x00028;</mo><mi>t</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msub><mi>V</mi><mn>0</mn></msub><mi>cos</mi><mo stretchy="false">&#x00028;</mo><mn>2</mn><mi>&#x003C0;</mi><mi>f</mi><mi>t</mi><mo>&#x0002B;</mo><mi>&#x003D5;</mi><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<p>At fixed frequency and strength a 180° shift reverses the voltage at the same time. A calibrated control chain transfers the phase setting to the next pulse.</p>

<p>X and Y rotations use drive phases 90° apart. The beam direction and camera position in the laboratory stay fixed.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/2106.14059">Dutta et al. · Ion control</a> · <a href="https://arxiv.org/abs/1612.00858">McKay et al. · Virtual Z</a></figcaption></figure>

<!-- lecture-page -->

## What a virtual Z actually changes

<p><strong>Question</strong>  If the controller changes only a phase reference, how can the <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> coefficient acquire a minus sign?</p>

<p>The controller tracks a reference for later rotations. A 180° frame update changes the sign of the second coefficient in the new coordinates. Storing the number alone applies no physical drive.</p>

<table><thead><tr><th>Experiment</th><th>What follows physically</th><th>Observation</th></tr></thead><tbody><tr><td>Read immediately</td><td>Energy-basis measurement</td><td>Unchanged populations</td></tr><tr><td>Apply the next pulse in the new frame</td><td>Drive waveform with shifted phase</td><td>Interference can change</td></tr><tr><td>Set 0° → 180° → 0° before driving</td><td>Drive at original phase</td><td>Same as holding 0° for the same time</td></tr></tbody></table>

<p>In superconducting hardware the electronics set the microwave phase. The same logic applies to the laser phase reference for ions. Later operations must consistently use the updated frame.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1612.00858">McKay et al. · Virtual Z</a> · <a href="https://arxiv.org/abs/2106.14059">Dutta et al. · Ion control</a></figcaption></figure>

<!-- lecture-page -->

## What holds a neutral atom?

<p>Focus a laser on a neutral rubidium atom. With light below the atomic resonance, the induced dipole can have lower potential energy at higher intensity.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/tweezer-en.svg' | relative_url }}" alt="What holds a neutral atom?" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>U</mi><mo stretchy="false">&#x00028;</mo><mi>x</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mi>C</mi><mi>I</mi><mo stretchy="false">&#x00028;</mo><mi>x</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0002C;</mo><mspace width="1em" /><mi>C</mi><mo>&#x0003E;</mo><mn>0</mn></mrow></math></div>

<p>Release a displaced atom and it feels a restoring force. The curve represents potential energy. Without cooling, the atom can overshoot and oscillate.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://news.mit.edu/2016/scientists-set-traps-atoms-single-particle-precision-1103">MIT · Optical tweezers</a></figcaption></figure>

<!-- lecture-page -->

## Closing gaps in a tweezer array

<p>Feed multiple radio frequencies into an acousto-optic deflector (AOD). The beams leave at different angles, and a lens focuses them at different sites.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/array-en.svg' | relative_url }}" alt="Closing gaps in a tweezer array" /></figure>

<p><strong>Question</strong>  Sites 1, 3, 4, 6 and 8 are occupied. Will turning off trap 8 and switching on trap 5 deliver its atom?</p>

<p><strong>Solution</strong>  Turn off the empty traps and slowly shift occupied foci. The last atom remains trapped during transport to site 5. Releasing it would leave the destination uncertain.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://news.mit.edu/2016/scientists-set-traps-atoms-single-particle-precision-1103">MIT · Optical tweezers</a></figcaption></figure>

<!-- lecture-page -->

## Occupancy and the bit value

<p>Choose two hyperfine sublevels within the electronic ground state of rubidium-87. Both logical states require an atom in the trap.</p>

<table><thead><tr><th>Physical case</th><th>Internal state</th><th>Occupancy image</th></tr></thead><tbody><tr><td>Empty site</td><td>No qubit</td><td>Dark</td></tr><tr><td>Prepared in 0</td><td>F = 1, mF = 0</td><td>Bright</td></tr><tr><td>Prepared in 1</td><td>F = 2, mF = 0</td><td>Bright</td></tr></tbody></table>

<p>Neglecting small field shifts, the gap corresponds to about 6.835 GHz.</p>

<p><strong>Readout sequence</strong>  Use state-selective light to eject <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. Switch it off and image the remaining atoms. With no other loss, an empty site records a previous 1.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1012.4387">Fuhrmanek et al. · Atom readout</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## Flipping only site 5

<p>Start at 00000. Shift only resonance 5 to f′ and apply one global inversion pulse.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/address-en.svg' | relative_url }}" alt="Flipping only site 5" /></figure>

<table><thead><tr><th>Address beam at site 5</th><th>Global drive frequency</th><th>Expected record</th></tr></thead><tbody><tr><td>On</td><td>f′</td><td>00001</td></tr><tr><td>On</td><td>f</td><td>11110</td></tr><tr><td>Off</td><td>f</td><td>11111</td></tr><tr><td>Off</td><td>f′</td><td>00000</td></tr></tbody></table>

<p>The model assumes well-resolved resonances and no illumination of neighboring sites.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=address">Address a site</a>　　 Sources　<a href="https://news.mit.edu/2016/scientists-set-traps-atoms-single-particle-precision-1103">MIT · Optical tweezers</a></figcaption></figure>

<!-- lecture-page -->

## How reliable is an empty site?

<p><strong>Question</strong>  Does a spread of motional energies guarantee poor readout? The distribution alone does not fix the error rate. Measure the misclassification rate for each prepared state.</p>

<table><thead><tr><th>Known input</th><th>Empty in 1,000</th><th>Present in 1,000</th><th>Error</th></tr></thead><tbody><tr><td>0</td><td>20</td><td>980</td><td>20/1,000 = 2%</td></tr><tr><td>1</td><td>960</td><td>40</td><td>40/1,000 = 4%</td></tr></tbody></table>

<p><strong>Worked example</strong>  These are hypothetical calibration counts. With equally likely inputs the mean error rate is</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mrow><mrow><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi><mi mathvariant="normal">r</mi></mrow></mrow></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="false">&#x00028;</mo><mn>0.02</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="false">&#x00028;</mo><mn>0.04</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mn>0.03</mn></mrow></math></div>

<p>A resonant photon has energy hf. Pulse strength, duration, scattering count and trap depth all affect the probability of ejection.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1012.4387">Fuhrmanek et al. · Atom readout</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## Rydberg blockade between two atoms

<p>Start in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. Excite A to a high-lying state <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>r</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, then drive B at its usual 1→r resonance. Interactions shift the energy of the doubly excited state at short distances.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/blockade-en.svg' | relative_url }}" alt="Rydberg blockade between two atoms" /></figure>

<p>The diagram shows an upward shift of <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>r</mi><mi>r</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. When the shift greatly exceeds the drive bandwidth, B stays near <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. Farther apart the shift weakens and the same pulse can excite B again.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## Five pulses using blockade to control a sign

<p>Use input 00 or 10, with B initially 0. R turns the amplitude pair by +45°. Assume complete blockade and calibrated phases.</p>

<table><thead><tr><th>Step</th><th>Operation</th><th>A starts in 0</th><th>A starts in 1</th></tr></thead><tbody><tr><td>①</td><td>R on B</td><td>B at +45°</td><td>B at +45°</td></tr><tr><td>②</td><td>1↔r pulse on A</td><td>A stays 0</td><td>A reaches r</td></tr><tr><td>③</td><td>2π pulse on B</td><td>Only B’s 1 term flips sign</td><td>Blockade prevents a change</td></tr><tr><td>④</td><td>Inverse of step ②</td><td>A at 0, B at −45°</td><td>A at 1, B at +45°</td></tr><tr><td>⑤</td><td>R on B</td><td>−45° + 45° = 0°</td><td>+45° + 45° = 90°</td></tr></tbody></table>

<p>Without blockade, the <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> component of B visits <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>r</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and returns as −<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. Its sign is relative to the <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> component.</p>

<p>Pulse ⑤ converts that difference to 0 or 1. Stopping at ④ would give equal probabilities for B in both cases.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## Does a larger array imply a better computer?

<p>Optical tweezers can rearrange neutral atoms. Superconducting circuits use fabricated couplers and fast electronic control. Compare performance on the same task.</p>

<table><thead><tr><th>Criterion</th><th>What to check</th></tr></thead><tbody><tr><td>Scale</td><td>Distinguish occupied sites from qubits used in a computation</td></tr><tr><td>Connectivity and time</td><td>Include motion, idling, measurement and reloading</td></tr><tr><td>Errors</td><td>Include loss and readout as well as gate errors</td></tr></tbody></table>

<p><strong>Example</strong>  Caltech’s array of roughly 6,100 atoms and Willow’s 105 physical qubits describe different experiments. These counts alone cannot identify which machine completes a particular calculation accurately first.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://www.caltech.edu/about/news/caltech-team-sets-record-with-6100-qubit-array">Caltech · Atom array</a> · <a href="https://quantumai.google/site-assets/downloads/willow-spec-sheet.pdf">Google · Willow</a></figcaption></figure>

<!-- lecture-page -->

## What does a circuit wire stand for?

<p>Label the upper wire A and the lower wire B. Inputs are on the left and time runs to the right. In these lectures every output string is in AB order.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/circuit-en.svg' | relative_url }}" alt="What does a circuit wire stand for?" /></figure>

<p>H acts only on A. A vertical link between a filled dot and a circled plus denotes a single two-qubit CNOT. The meters mark final fluorescence readout.</p>

<p>A wire follows a qubit through time. The trapped ion can remain at the same position throughout.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## Computing X, Z and H on amplitudes

<p>Write the input as <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>a</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. The first entry belongs to 0.</p>

<table><thead><tr><th>Gate</th><th>Output for (a, b)</th><th>Action</th></tr></thead><tbody><tr><td>X</td><td>(b, a)</td><td>Exchange the amplitudes</td></tr><tr><td>Z</td><td>(a, −b)</td><td>Reverse the sign on 1</td></tr><tr><td>H</td><td>((a+b)/√2, (a−b)/√2)</td><td>Use the sum and difference</td></tr></tbody></table>

<p><strong>Question</strong>  Apply Z and then H to <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. What is the final bit?</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mtext>&#x000A0;</mtext><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mi>Z</mi></mrow></mover><mspace width="0.278em" /><mtext>&#x000A0;</mtext><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mi>a</mi><mi>&#x02032;</mi></msup><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x02212;</mo><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><mn>0</mn><mo>&#x0002C;</mo><mspace width="2em" /><msup><mi>b</mi><mi>&#x02032;</mi></msup><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><mn>1</mn></mrow></math></div>

<p>H cancels the contributions to 0 and reinforces those to 1. The readout is always 1.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=gates">Single-qubit gates</a>　　 Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## Is a single 2 μs pulse an H gate?

<p>R and H both take <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> to <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. To identify the operation, compare their action on <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> using the same phase convention.</p>

<table><thead><tr><th>Input</th><th>R alone</th><th>Z followed by R</th><th>Definition of H</th></tr></thead><tbody><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>One common phase cannot correct both outputs in the first column. A sign confined to one input becomes a relative phase in a superposition.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>H</mi><mo>&#x0003D;</mo><msub><mi>R</mi><mi>y</mi></msub><mo stretchy="false">&#x00028;</mo><mi>&#x003C0;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo><mi>Z</mi></mrow></math></div>

<p>Apply the rightmost Z first. Combine a frame update with a laser rotation for ions or a microwave rotation for a transmon. The 2 μs calibration belongs only to this ion model.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1612.00858">McKay et al. · Virtual Z</a> · <a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## Combining two amplitude pairs

<p>Prepare A with amplitudes (a,b) and B independently with (c,d). Select one term from each parenthesis and multiply to obtain four terms.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mi>a</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo stretchy="false">&#x00028;</mo><mi>c</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>d</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>a</mi><mi>c</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>a</mi><mi>d</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mi>c</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mi>d</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<table><thead><tr><th>Preparation</th><th>Nonzero terms</th><th>Probability per term</th></tr></thead><tbody><tr><td>A in an equal superposition, B at 0</td><td>00, 10</td><td>1/2</td></tr><tr><td>A in an equal superposition, B at 1</td><td>01, 11</td><td>1/2</td></tr><tr><td>Both independently in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>00, 01, 10, 11</td><td>1/4</td></tr></tbody></table>

<p>In the last row each amplitude is (1/√2) × (1/√2) = 1/2. Squaring gives 1/4.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## Reading the control in CNOT and CZ

<p>A controls B. On the A = 1 terms, CNOT applies X to B and CZ applies Z. Neither operation requires a measurement of A.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/controlled-en.svg' | relative_url }}" alt="Reading the control in CNOT and CZ" /></figure>

<table><thead><tr><th>Input</th><th>CNOT</th><th>CZ</th><th>Z on B alone</th></tr></thead><tbody><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>If B has amplitudes (0,1), then B is <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. Flipping B therefore takes <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> to <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## Where does the minus sign belong?

<p><strong>Question</strong>  If the amplitudes of B become (0,−1), can its readout become −1?</p>

<p>The labels 0 and 1 name the basis states. In the pair (0,−1), the entries are coefficients of <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. There is no basis label −1 in this convention.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02297;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02297;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x02297;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<p>The symbol ⊗ combines the two states. Scalar signs multiply, so the two minus signs in the second line cancel.</p>

<p><strong>Check</strong>  What happens to −<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>? The control label is 1, so CNOT flips B and carries the coefficient −1 along.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a> · <a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## Checking all signs after five pulses

<p>Revisit the Rydberg sequence with B initially 1 as well. B receives R → Z → R for A = 0, and R → R for A = 1.</p>

<table><thead><tr><th>Input</th><th>Five-pulse output</th><th>With pre-correction</th></tr></thead><tbody><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>For input 11, B starts at 90° in the amplitude plane and rotates twice by 45°. It reaches 180°, giving −<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>.</p>

<p><strong>Correction</strong>  First apply an unblocked 2π pulse to B. It introduces −1 only in the two rows with input B = 1. This cancels the later signs and gives the standard CNOT on all four terms.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## One circuit, different control hardware

<p>Starting from <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, prepare an equal positive superposition on A and apply CNOT. For this input R suffices for the preparation.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/implement-en.svg' | relative_url }}" alt="One circuit, different control hardware" /></figure>

<table><thead><tr><th>Operation</th><th>Trapped ions</th><th>Neutral atoms</th></tr></thead><tbody><tr><td>Single site</td><td>Resonant laser rotation</td><td>Address beam and resonant drive</td></tr><tr><td>Two sites</td><td>Shared motion mediates entanglement, with local rotations</td><td>Rydberg blockade with phase correction</td></tr><tr><td>Readout</td><td>Site-resolved fluorescence</td><td>Image after selective removal</td></tr></tbody></table>

<p>A single circuit symbol can require different numbers and durations of pulses across devices.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## A two-gate route to entanglement

<p>Start in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. Apply H on A, then flip B only in the term with A = 1.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>H</mi><mi>A</mi></msub></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<p>The output cannot be written as a product of a state of A and a state of B. A pure state that cannot be factored in this way is entangled.</p>

<p><strong>Reason</strong>  Nonzero coefficients ac for 00 and bd for 11 would require all four factors a, b, c and d to be nonzero. Then ad and bc for 01 and 10 could not vanish.</p>

<p><strong>Readout</strong>  Each ion is equally likely to be bright or dark. Whenever A is dark, B is dark too. These photographs alone cannot identify the preparation.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## Can four equal probabilities hide entanglement?

<p>Prepare each ion in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. CZ changes only the sign of the 11 term.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<p>The A = 0 term carries <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> on B and the A = 1 term carries <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. No single state of B factors out. The qubits are already entangled despite four equal direct probabilities.</p>

<p><strong>Check</strong>  H on B maps the two states to <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, leaving only 00 and 11. Starting instead with B in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> gives CZ no 11 term to change, so no entanglement is created.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=cz">CZ and entanglement</a>　　 Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## Are equal counts of 00 and 11 enough?

<p>Compare a coin-selected 00 or 11 with a coherent entangled pair of the same sign. Each column describes a fresh trial stopped at that stage.</p>

<table><thead><tr><th>Preparation</th><th>Direct</th><th>After CNOT</th><th>CNOT, then R on A</th></tr></thead><tbody><tr><td>Coin</td><td>00, 11 equally</td><td>00, 10 equally</td><td>00, 10 equally</td></tr><tr><td>Entangled</td><td>00, 11 equally</td><td>00, 10 equally</td><td>Only 10</td></tr></tbody></table>

<p><strong>Coin</strong>  Each input to R is either 0 or 1. Both have probability 1/2 of yielding 1 after R.</p>

<p><strong>Entangled pair</strong>  After CNOT the two components retain their phase relationship. Their contributions to 00 cancel through R.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>R</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo></mrow><mn>2</mn></mfrac><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<p>A single 10 fits both models. Ten consecutive independent 10 results have probability 1/1,024 under the coin model.</p>

<figure class="qa-links"><figcaption>Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## Why can one CNOT produce four outcomes?

<p>Starting in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, apply R on A, one CNOT and R on A, then measure. Just before the last R the state is (<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> + <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>)/√2.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/branches-en.svg' | relative_url }}" alt="Why can one CNOT produce four outcomes?" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>&#x003C8;</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<p>The A = 0 contributions end in 00 and 01. Different B labels keep them from cancelling. Each record has probability 1/4, so A is dark with probability 1/4 + 1/4 = 1/2.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=interf">The second CNOT</a></figcaption></figure>

<!-- lecture-page -->

## What can interfere after a second CNOT?

<p>Add phase φ to the first R on A. Two CNOTs return B to 0. Fix the phase of the last R. The two amplitudes reaching 10 are 1/2 and <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup><mo>&#x0002F;</mo><mn>2</mn></mrow></math>.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>10</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msup><mrow><mo stretchy="true" fence="true" form="prefix">&#x0007C;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup></mrow><mn>2</mn></mfrac><mo stretchy="true" fence="true" form="postfix">&#x0007C;</mo></mrow><mn>2</mn></msup><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><mi>cos</mi><mi>&#x003D5;</mi></mrow><mn>2</mn></mfrac></mrow></math></div>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/phasecurve-en.svg' | relative_url }}" alt="What can interfere after a second CNOT?" /></figure>

<p>At 90° the arrows are perpendicular. The squared length is 1/4 + 1/4 = 1/2. Without the second CNOT the paths end at 10 and 11, giving A = 1 with probability 1/2 for all φ.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=interf">The second CNOT</a></figcaption></figure>

<!-- lecture-page -->

## Does discarding the record restore interference?

<p>Apply R on A, one CNOT, then R on A. Either measure B or leave it alone. Finally apply R on B and read both ions. Always start in 00.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/mid-en.svg' | relative_url }}" alt="Does discarding the record restore interference?" /></figure>

<p><strong>Without the measurement</strong>  The B contributions meet again and cancel for 01 and 10. Only 00 and 11 remain, each at 50%.</p>

<p><strong>Read B and discard its result</strong>  The apparatus has acquired distinguishing information. Averaging over the two outcomes now gives 25% for each of 00, 01, 10 and 11.</p>

<p>In this ideal two-case comparison, 01 or 10 identifies the intermediate readout. A single 00 is inconclusive.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=mid">Mid-circuit readout</a></figcaption></figure>

<!-- lecture-page -->

## What remains on A after reading only B?

<p>Group the state just before the intermediate readout by B. This time, after reading B, apply no further pulse to B. Apply one more R only to A.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<table><thead><tr><th>Intermediate record</th><th>A amplitude angle</th><th>After another R on A</th></tr></thead><tbody><tr><td>B = 0</td><td>45°</td><td>90° → 1</td></tr><tr><td>B = 1</td><td>135°</td><td>180° → 0</td></tr></tbody></table>

<p>Selecting only B-bright trials gives A = 1 with certainty. Pooling both records gives A = 1 half the time.</p>

<p><strong>Change one condition</strong>  Reading A as well and deleting its record destroys the interference between its two terms. Even within B-bright trials, A is now equally likely to give either result after R.</p>

<!-- lecture-page -->

## Choosing the next pulse from a measurement

<p>Send the result of B to the controller during the same run. While A retains coherence, select the phase of its last pulse using that result. This is feed-forward.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/feed-en.svg' | relative_url }}" alt="Choosing the next pulse from a measurement" /></figure>

<table><thead><tr><th>B record</th><th>Initial angle of A</th><th>Final turn</th><th>A result</th></tr></thead><tbody><tr><td>0</td><td>45°</td><td>+45°</td><td>90° → 1</td></tr><tr><td>1</td><td>135°</td><td>−45°</td><td>90° → 1</td></tr></tbody></table>

<p>In the second branch a 180° pulse-phase change reverses the turn. With reliable, timely control both branches give A = 1.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=feed">Feed-forward</a></figcaption></figure>

<!-- lecture-page -->

## The same gates in different orders

<p>Start at 00. H acts only on A. Inspect the occupied control labels at the moment the CNOT is applied.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/order-en.svg' | relative_url }}" alt="The same gates in different orders" /></figure>

<p><strong>H first</strong>  The terms 00 and 10 appear. CNOT sends 10 to 11. The entangled output gives 00 and 11 equally often.</p>

<p><strong>CNOT first</strong>  On input 00 the target does not flip. H then produces only 00 and 10. B stays at 0.</p>

<p>These two operations do not commute. Exchanging their order can change the result.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=order">Order and inverse</a>　　 Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## Undoing entanglement and recovering the input

<p>After putting on socks and shoes, take the shoes off first. Undo a circuit from the last step backward. H and CNOT each undo themselves when applied twice.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/undo-en.svg' | relative_url }}" alt="Undoing entanglement and recovering the input" /></figure>

<p><strong>Question</strong>  If the input changes to 10, will the output still be 00? There is no intermediate measurement.</p>

<p><strong>Solution</strong>  The consecutive CNOTs cancel. The two H gates take A through <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> → <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> → <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>. B returns to 0. The record is always 10.</p>

<p>For a reversible circuit use the inverse of each gate in reverse order. Some gates require a different gate to undo them.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=order">Order and inverse</a>　　 Sources　<a href="https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.QuantumCircuit#inverse">IBM Quantum · Inverse circuits</a></figcaption></figure>

<!-- lecture-page -->

## Which ion changes brightness after acting on B?

<p><strong>Final problem</strong>  Prepare the ions in 10. Insert a single Z on B between the two CNOTs of the previous circuit. Read both ions together only at the end.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/final-en.svg' | relative_url }}" alt="Which ion changes brightness after acting on B?" /></figure>

<p><strong>Prediction</strong>  Locate the negative sign just after ①. At ② and ④ flip B in terms with A = 1. At ③ change only the signs of terms with B = 1.</p>

<p>Z alone leaves the current readout probabilities unchanged. Predict which output cancels when the last H takes sums and differences.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=final">Middle gate</a></figcaption></figure>

<!-- lecture-page -->

## Locating the sign change

<p>A begins in <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, so the first H gives 10 a negative sign. CNOT moves 10 to 11 with the sign intact.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>H</mi><mi>A</mi></msub></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<p>Z on B multiplies the existing −1 by −1. When the second CNOT returns B to 0, the two amplitudes on A have the same positive sign.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>Z</mi><mi>B</mi></msub></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><msub><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mi>A</mi></msub><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><msub><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mi>B</mi></msub><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>H</mi><mi>A</mi></msub></mrow></mover><mspace width="0.278em" /><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<p><strong>Readout</strong>  Both ions are bright. Without Z, A is <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> before the last H, so only A is dark. The second CNOT couples B and A again, making the difference visible on A.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=final">Middle gate</a></figcaption></figure>

<!-- lecture-page -->

## Final check with CZ in place of Z

<p>Only 00 and 11 are occupied just before ③. To test whether two gates agree here, locate the component on which they act differently.</p>

<table><thead><tr><th>Term</th><th>Amplitude before ③</th><th>After Z on B</th><th>After CZ</th></tr></thead><tbody><tr><td>00</td><td>+1/√2</td><td>+1/√2</td><td>+1/√2</td></tr><tr><td>01</td><td>0</td><td>0</td><td>0</td></tr><tr><td>10</td><td>0</td><td>0</td><td>0</td></tr><tr><td>11</td><td>−1/√2</td><td>+1/√2</td><td>+1/√2</td></tr></tbody></table>

<p>Only Z on B changes the sign of 01. Its amplitude is zero here, so the two states immediately after ③ coincide. The remaining gates are identical. Both circuits yield 00 with certainty.</p>

<p><strong>How to read a circuit</strong>  Write the input, identify the nonzero terms and track their labels and signs through each gate. Add the amplitudes that reach each final result before squaring its magnitude.</p>

<figure class="qa-links"><figcaption>Web experiment　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=en&amp;lab=final">Middle gate</a>　　 Sources　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- ko -->

## 사진에 밝은 점이 하나뿐이라면

<p>카메라 앞에 칼슘 이온 두 개를 가둔다. 제어를 마치고 두 위치를 함께 촬영했더니 왼쪽에만 밝은 점이 찍혔다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/camera-ko.svg' | relative_url }}" alt="사진에 밝은 점이 하나뿐이라면" /></figure>

<p>오른쪽 이온이 사라진 걸까? 두 위치를 따로 보지 않고 검출한 광자 수만 더했다면 어떤 정보를 잃었을까?</p>

<!-- lecture-page -->

## 같은 사진을 만드는 세 가지 상황

<p>어두운 위치를 1로 읽기 전에 어떤 입자를 가두었고 어떤 빛을 썼는지 확인한다.</p>

<table><thead><tr><th>장치</th><th>빛을 비춘 목적</th><th>어두운 위치의 가능한 의미</th></tr></thead><tbody><tr><td>칼슘 이온</td><td>특정 내부 상태만 형광을 냄</td><td>이온은 남아 있지만 어두운 상태</td></tr><tr><td>중성원자 배열</td><td>원자 유무 촬영</td><td>처음부터 원자가 없음</td></tr><tr><td>중성원자 선택 판독</td><td>한 상태를 밀어낸 후 촬영</td><td>해당 상태의 원자가 제거됨</td></tr></tbody></table>

<h3>사진에서 회로까지</h3>

<ol><li>입자를 붙잡는 장치와 상태를 바꾸는 장치를 구분한다.</li><li>레이저가 바꾼 진폭을 추적하고 형광 기록의 확률을 계산한다.</li><li>두 입자 사이의 상호작용을 회로 기호와 연결한다.</li></ol>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 이온을 가두는 전극

<div class="lecture-columns"><div><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/trap.jpg' | relative_url }}" alt="이온을 보관하고 이동하는 전극 칩" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Ion_Trap_(5941039382).jpg">J. Amini / NIST</a> · <a href="https://www.nist.gov/copyrights-disclaimers">Public domain (US)</a> · 원본</figcaption></figure><figure><img src="{{ '/assets/courses/quantum-algorithms/fig/chip.jpg' | relative_url }}" alt="베릴륨 이온의 위치를 표시한 전극 사진" /><figcaption><a href="https://commons.wikimedia.org/wiki/File:Ion_Trap_(6099414213).jpg">NIST</a> · <a href="https://www.nist.gov/copyrights-disclaimers">Public domain (US)</a> · 원본</figcaption></figure></div><div><p>전하를 띤 원자를 이온이라고 한다. 미세 전극에 전압을 걸어 이온을 칩 표면에서 조금 떨어진 진공 속에 붙잡는다.</p><p>위 사진의 고리와 가지는 이온을 가두거나 옮기는 구역이다. 아래 사진의 붉은 점은 베릴륨 이온의 위치를 표시한다.</p><p>다음 그림에서는 전기장이 하는 일을 보기 위해 네 막대의 단면으로 단순화한다.</p></div></div>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a></figcaption></figure>

<!-- lecture-page -->

## 한 방향으로 모으면 다른 방향으로 퍼진다

<p>양이온을 중심보다 조금 오른쪽에 둔다. 좌우 전극이 음전하 쪽이면 더 가까운 오른쪽 전극이 세게 끌어당긴다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/saddle-ko.svg' | relative_url }}" alt="한 방향으로 모으면 다른 방향으로 퍼진다" /></figure>

<p><strong>문제</strong>  오른쪽으로 움직이는 도중 전압의 부호를 뒤집으면 위치와 속도도 즉시 뒤집힐까?</p>

<p><strong>해설</strong>  힘의 방향이 바뀐다. 속도는 연속이므로 잠시 더 오른쪽으로 가면서 느려진다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a></figcaption></figure>

<!-- lecture-page -->

## 계속 켜 두는 것은 무엇일까?

<p>적절한 전압과 주파수에서 두 방향의 모으기와 퍼뜨리기를 빠르게 교대하면 작은 떨림과 함께 이온이 중심 부근에 머문다. 기둥 길이 방향은 별도 전극으로 가둔다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/timing-ko.svg' | relative_url }}" alt="계속 켜 두는 것은 무엇일까?" /></figure>

<p>포획용 전압은 제어와 측정 사이에도 유지한다. 729 nm 제어광을 끄고 397 nm 측정광과 보조광을 켜는 동안에도 이온은 갇혀 있다.</p>

<p><strong>구분</strong>  전극은 위치를 잡고, 공명광은 내부 상태를 바꾼다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a> · <a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## 칼슘 이온의 두 내부 상태

<p>칼슘-40 양이온 한 개에는 전자 19개가 있다. 사용할 두 상태를 각각 4S₁/₂와 3D₅/₂ 준위에서 하나씩 고른다. 두 상태 모두 전하는 +1이다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/ca-ko.svg' | relative_url }}" alt="칼슘 이온의 두 내부 상태" /></figure>

<p>제어할 때 729 nm 공명광으로 두 상태를 결합한다. 읽을 때는 397 nm 빛을 주로 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 흡수한다. 866 nm 보조광은 다른 준위로 빠진 이온을 형광 순환에 복귀시킨다.</p>

<p><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>은 판독 시간 동안 오래 살아남아 거의 빛을 내지 않는다고 가정한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a> · <a href="https://arxiv.org/abs/2106.14059">Dutta et al. · Ion control</a></figcaption></figure>

<!-- lecture-page -->

## 광자를 셀 때 시행의 단위

<p>매번 이온을 새로 준비한 뒤 420 μs 동안 광자를 센다. 6회 이상이면 밝음 0, 5회 이하면 어두움 1로 분류하는 예다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/counts-ko.svg' | relative_url }}" alt="광자를 셀 때 시행의 단위" /></figure>

<p><strong>질문</strong>  처음 두 상태가 반반이었다면 매 광자마다 다시 50%의 추첨을 할까?</p>

<p><strong>해설</strong>  한 판독 구간의 여러 신호는 같은 이온에서 나온다. 밝은 순환에 들어가면 여러 광자를 산란할 수 있다. 독립 시행은 다시 상태를 준비할 때 시작된다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## 첫 형광이 1.2칸에서 관측됐다면

<p>밝은 상태는 한 칸에 평균 한 개를 방출하고 어두운 상태는 전혀 방출하지 않는 모형이다. 배경은 없고 방출한 광자를 모두 검출한다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/first-ko.svg' | relative_url }}" alt="첫 형광이 1.2칸에서 관측됐다면" /></figure>

<p>처음 상태는 (<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> + <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>)/√2이다. 첫 광자가 나오기 전까지는 두 성분이 모두 남는다. 1.2칸에서 광자를 검출하는 순간 이 기록과 양립하는 성분은 밝은 쪽뿐이다.</p>

<p>1.2는 이 모형의 무차원 시간이다. 실제로는 방출된 광자를 놓칠 수 있어 첫 방출과 첫 검출의 시각을 구분한다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=dark">무방출과 첫 광자</a>　　 출처　<a href="https://arxiv.org/abs/quant-ph/9702007">Plenio &amp; Knight · Quantum jumps</a> · <a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## 한 개도 나오지 않을 때의 진폭

<p>포아송 모형에서 측정광을 t칸 비춰도 방출이 없을 확률은 밝을 때 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi></mrow></msup></mrow></math>, 어두울 때 1이다.</p>

<p>확률의 제곱근 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi><mo>&#x0002F;</mo><mn>2</mn></mrow></msup></mrow></math>를 밝은 쪽 진폭에 곱한다. 두 진폭의 크기를 제곱한 합이 1이 되도록 맞춘다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><msub><mi>&#x003C8;</mi><mrow><mrow><mi mathvariant="normal">n</mi><mi mathvariant="normal">o</mi></mrow></mrow></msub><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi><mo>&#x0002F;</mo><mn>2</mn></mrow></msup><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi></mrow></msup></mrow></msqrt></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>1</mn><mo>&#x02223;</mo><mn>0</mn><mtext>&#x000A0;</mtext><mrow><mi mathvariant="normal">p</mi><mi mathvariant="normal">h</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">t</mi><mi mathvariant="normal">o</mi><mi mathvariant="normal">n</mi><mi mathvariant="normal">s</mi></mrow><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mo>&#x02212;</mo><mi>t</mi></mrow></msup></mrow></mfrac></mrow></math></div>

<table><thead><tr><th>경과 시간</th><th>광자 0개일 때 어두울 확률</th></tr></thead><tbody><tr><td>1.2</td><td>76.9%</td></tr><tr><td>3</td><td>95.3%</td></tr></tbody></table>

<p>광자가 없어도 조건부 상태는 어두운 쪽으로 점차 바뀐다. 두 기록에 공통인 붕괴 시각은 없다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=dark">무방출과 첫 광자</a>　　 출처　<a href="https://arxiv.org/abs/quant-ph/9702007">Plenio &amp; Knight · Quantum jumps</a></figcaption></figure>

<!-- lecture-page -->

## 측정광을 꺼 둔 경우와 비교하기

<p><strong>문제</strong>  3칸 동안 광자가 없었다. 이 기록만 보고 어두울 확률이 95.3%라고 말할 수 있을까?</p>

<table><thead><tr><th>실험 조건</th><th>밝을 때도 조용할 확률</th><th>판단</th></tr></thead><tbody><tr><td>측정광 꺼짐</td><td>1</td><td>두 성분을 구별할 정보가 없음</td></tr><tr><td>측정광 켜짐, 완전 검출</td><td>약 0.050</td><td>어두운 쪽으로 조건부 상태 변화</td></tr><tr><td>측정광 켜짐, 일부 손실</td><td>완전 검출 때보다 큼</td><td>미검출 방출 가능</td></tr></tbody></table>

<p><strong>해설</strong>  측정광이 꺼져 있고 다른 상호작용도 없으면 에너지 점유율은 반반이다. 측정광을 켜면 방출 가능성 자체가 두 상태를 구별한다.</p>

<p>검출기를 가려도 이미 바깥으로 나간 광자가 상태 정보를 담고 있다면 간섭은 약해질 수 있다. 사람이 화면을 본 시각으로 측정을 정의할 수 없다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/quant-ph/9702007">Plenio &amp; Knight · Quantum jumps</a></figcaption></figure>

<!-- lecture-page -->

## 두 이온을 합계만으로 읽는 한계

<p>왼쪽 A와 오른쪽 B 순서로 적는다. 각 영역의 광자 수를 밝으면 23회, 어두우면 1회로 고정해 보자. 실제 기록에는 요동이 있다.</p>

<table><thead><tr><th>AB</th><th>A의 기록</th><th>B의 기록</th><th>합계</th></tr></thead><tbody><tr><td>00</td><td>23</td><td>23</td><td>46</td></tr><tr><td>01</td><td>23</td><td>1</td><td>24</td></tr><tr><td>10</td><td>1</td><td>23</td><td>24</td></tr><tr><td>11</td><td>1</td><td>1</td><td>2</td></tr></tbody></table>

<p><strong>문제</strong>  01과 10 중 하나로 준비했다. 합계만 볼 수 있는 장치에서 두 입력을 어떻게 구별할까?</p>

<p><strong>풀이</strong>  첫 측정 전에 A만 뒤집는다. 01은 11이 되어 2회, 10은 00이 되어 46회다. 이상적으로 왼쪽 이온만 조작할 수 있어야 한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/0802.1684">Myerson et al. · Ion readout</a></figcaption></figure>

<!-- lecture-page -->

## 펄스 한 번에 생기는 두 부호

<p>일정한 세기에서 4 μs에 처음 반전되도록 맞춘다. 그 절반인 2 μs 펄스를 R이라고 쓰자. 구동 위상은 실수 진폭 평면에서 반시계로 돌도록 정한다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/rotate-ko.svg' | relative_url }}" alt="펄스 한 번에 생기는 두 부호" /></figure>

<p><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 출발하는 화살표는 0°에서 45°로, <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 출발하면 90°에서 135°로 간다. 두 번째 경우에만 가로 좌표가 음수다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>R</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mo>&#x0002C;</mo><mspace width="2em" /><mi>R</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=pulse">두 가지 회전각</a>　　 출처　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a></figcaption></figure>

<!-- lecture-page -->

## 90° 펄스와 45° 화살표

<p>하나의 조작을 두 그림에서 표현한다. 실수 진폭 평면은 두 계수 자체를 좌표로 쓴다. 블로흐 구는 한 큐비트의 물리적 상태를 나타내는 구다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>R</mi><mi>y</mi></msub><mo stretchy="false">&#x00028;</mo><mi>&#x003B8;</mi><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mi>cos</mi><mo stretchy="false">&#x00028;</mo><mi>&#x003B8;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>sin</mi><mo stretchy="false">&#x00028;</mo><mi>&#x003B8;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<table><thead><tr><th>펄스 길이</th><th>구 위의 회전각 θ</th><th>진폭 평면의 각 θ/2</th><th>초기 0에서 출발한 결과</th></tr></thead><tbody><tr><td>2 μs</td><td>90°</td><td>45°</td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td>4 μs</td><td>180°</td><td>90°</td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td>8 μs</td><td>360°</td><td>180°</td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td>16 μs</td><td>720°</td><td>360°</td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>회전각이 90°이면 두 계수는 cos 45°와 sin 45°다. 둘 다 1/√2이므로 두 측정 확률은 각각 1/2이다.</p>

<p><strong>주의</strong>  <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>은 두 진폭이 같은 양의 부호인 중첩을 뜻한다. 회전의 각도와 두 성분 사이의 위상차는 서로 다른 질문에 답한다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=pulse">두 가지 회전각</a>　　 출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## 180°를 어디에 더했는가

<p>두 화살표를 모두 뒤집으면 서로 벌어진 각은 같다. 한 화살표만 뒤집으면 두 화살표 사이의 각이 180° 달라진다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/signs-ko.svg' | relative_url }}" alt="180°를 어디에 더했는가" /></figure>

<p><strong>전체 위상</strong>  두 계수를 모두 −1배 하면 이후의 모든 진폭에 같은 부호가 붙는다. 제곱한 크기는 같다. 따라서 고립된 큐비트의 8 μs와 16 μs 결과는 관측으로 구별할 수 없다.</p>

<p><strong>상대위상</strong>  한 성분만 뒤집으면 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>와 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>가 서로 바뀐다. 같은 후속 펄스를 주면 결과가 달라질 수 있다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## 레이저를 움직이지 않고 위상을 바꾸는 법

<p>제어기에 저장한 위상값을 바꾼다. 한 구현에서는 디지털 신호 합성기(DDS)가 전기 신호를 만들고, 음향광학 변조기(AOM)가 이 신호로 회절광을 조절한다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/dds-ko.svg' | relative_url }}" alt="레이저를 움직이지 않고 위상을 바꾸는 법" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>V</mi><mo stretchy="false">&#x00028;</mo><mi>t</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msub><mi>V</mi><mn>0</mn></msub><mi>cos</mi><mo stretchy="false">&#x00028;</mo><mn>2</mn><mi>&#x003C0;</mi><mi>f</mi><mi>t</mi><mo>&#x0002B;</mo><mi>&#x003D5;</mi><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<p>주파수와 세기가 같아도 φ를 180° 바꾸면 같은 시각의 전압 부호가 뒤집힌다. 제어계는 이 위상을 보정해 다음 펄스에 전달한다.</p>

<p>X축과 Y축은 구동 위상이 90° 다른 두 회전축이다. 실험대 위에서 레이저가 진행하는 방향이나 카메라 위치는 그대로다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/2106.14059">Dutta et al. · Ion control</a> · <a href="https://arxiv.org/abs/1612.00858">McKay et al. · Virtual Z</a></figcaption></figure>

<!-- lecture-page -->

## 펄스 없이 Z를 구현한다는 뜻

<p><strong>질문</strong>  제어기가 기준 위상만 바꿨는데 어떻게 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> 성분에 마이너스가 붙을까?</p>

<p>제어기는 이후 모든 회전의 기준을 기억한다. 기준을 180° 바꾸면 같은 물리 상태를 새 기준으로 표시할 때 두 번째 계수의 부호가 바뀐다. 저장된 숫자만 바꾼 순간에 물리적인 구동이 발생하지는 않는다.</p>

<table><thead><tr><th>실험</th><th>실제로 이어지는 조작</th><th>관측</th></tr></thead><tbody><tr><td>기준 변경 직후 바로 읽기</td><td>에너지 기준 측정</td><td>두 확률 유지</td></tr><tr><td>기준을 반영한 다음 펄스</td><td>구동 파형의 위상 변경</td><td>간섭 결과가 달라질 수 있음</td></tr><tr><td>다음 펄스 전 0° → 180° → 0°</td><td>원래 위상으로 구동</td><td>같은 시간 동안 0°를 유지한 경우와 같음</td></tr></tbody></table>

<p>초전도 장치에서는 제어 전자회로가 마이크로파의 위상을 정한다. 이온에서는 같은 논리가 레이저를 조절하는 위상 기준에 적용된다. 이후 조작에도 기준 변경을 일관되게 반영해야 한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1612.00858">McKay et al. · Virtual Z</a> · <a href="https://arxiv.org/abs/2106.14059">Dutta et al. · Ion control</a></figcaption></figure>

<!-- lecture-page -->

## 중성원자는 무엇으로 붙잡을까?

<p>전하가 없는 루비듐 원자에 초점을 좁힌 빛을 비춘다. 공명보다 주파수가 낮은 빛에서 원자의 유도 쌍극자는 밝은 곳에서 더 낮은 위치 에너지를 가질 수 있다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/tweezer-ko.svg' | relative_url }}" alt="중성원자는 무엇으로 붙잡을까?" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>U</mi><mo stretchy="false">&#x00028;</mo><mi>x</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mi>C</mi><mi>I</mi><mo stretchy="false">&#x00028;</mo><mi>x</mi><mo stretchy="false">&#x00029;</mo><mo>&#x0002C;</mo><mspace width="1em" /><mi>C</mi><mo>&#x0003E;</mo><mn>0</mn></mrow></math></div>

<p>초점에서 벗어난 원자를 놓으면 중심 쪽으로 힘을 받는다. 그림의 곡선은 위치 에너지다. 냉각이 없으면 원자는 중심을 지나쳐 진동할 수 있다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://news.mit.edu/2016/scientists-set-traps-atoms-single-particle-precision-1103">MIT · Optical tweezers</a></figcaption></figure>

<!-- lecture-page -->

## 빈자리를 없애는 광집게 배열

<p>한 광선을 음향광학 편향기(AOD)에 넣고 여러 주파수의 신호를 가하면 서로 다른 각도로 빛이 나간다. 렌즈는 그 빛을 여러 곳에 모은다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/array-ko.svg' | relative_url }}" alt="빈자리를 없애는 광집게 배열" /></figure>

<p><strong>문제</strong>  여덟 자리 중 1, 3, 4, 6, 8번이 찼다. 8번을 껐다가 5번을 켜면 그 원자가 옮겨질까?</p>

<p><strong>풀이</strong>  빈 집게를 끄고 채워진 집게의 초점을 천천히 옮긴다. 8번 원자가 포획된 채 5번에 도착한다. 단순히 끄면 원자가 자유롭게 움직여 도착을 보장할 수 없다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://news.mit.edu/2016/scientists-set-traps-atoms-single-particle-precision-1103">MIT · Optical tweezers</a></figcaption></figure>

<!-- lecture-page -->

## 원자가 있다는 사실과 큐비트 값

<p>루비듐-87의 바닥 전자 상태 안에 있는 두 초미세 준위를 고른다. 두 상태 모두 원자 한 개가 광집게 안에 있다.</p>

<table><thead><tr><th>물리적 상황</th><th>내부 상태</th><th>원자 유무 사진</th></tr></thead><tbody><tr><td>빈자리</td><td>큐비트 없음</td><td>어두움</td></tr><tr><td>0으로 준비</td><td>F = 1, mF = 0</td><td>밝음</td></tr><tr><td>1로 준비</td><td>F = 2, mF = 0</td><td>밝음</td></tr></tbody></table>

<p>외부장에 의한 작은 이동을 무시하면 에너지 차이를 주파수로 바꾼 값은 약 6.835 GHz다.</p>

<p><strong>판독 순서</strong>  <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>만 공명하는 빛으로 밀어낸다. 그 빛을 끈 뒤 남은 원자를 촬영한다. 다른 손실이 없다면 빈자리가 판독 전 1을 뜻한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1012.4387">Fuhrmanek et al. · Atom readout</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 5번만 뒤집는 선택 조작

<p>00000에서 5번의 공명만 f에서 f′로 옮긴 뒤 전체에 반전 펄스를 한 번 준다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/address-ko.svg' | relative_url }}" alt="5번만 뒤집는 선택 조작" /></figure>

<table><thead><tr><th>5번 선택광</th><th>전체 구동 주파수</th><th>예상 판독</th></tr></thead><tbody><tr><td>켬</td><td>f′</td><td>00001</td></tr><tr><td>켬</td><td>f</td><td>11110</td></tr><tr><td>끔</td><td>f</td><td>11111</td></tr><tr><td>끔</td><td>f′</td><td>00000</td></tr></tbody></table>

<p>두 공명을 충분히 구별하고 이웃으로 빛이 새지 않는 모형이다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=address">원자 선택</a>　　 출처　<a href="https://news.mit.edu/2016/scientists-set-traps-atoms-single-particle-precision-1103">MIT · Optical tweezers</a></figcaption></figure>

<!-- lecture-page -->

## 빈자리 판독은 얼마나 믿을 수 있을까?

<p><strong>질문</strong>  원자마다 운동 에너지가 다르면 무조건 판독 오류가 클까? 에너지 분포만으로는 오류율을 정할 수 없다. 각 입력에서 잘못 분류될 확률을 따로 측정한다.</p>

<table><thead><tr><th>따로 준비한 입력</th><th>1,000회 중 빈자리</th><th>1,000회 중 남은 원자</th><th>오류</th></tr></thead><tbody><tr><td>0</td><td>20</td><td>980</td><td>20/1,000 = 2%</td></tr><tr><td>1</td><td>960</td><td>40</td><td>40/1,000 = 4%</td></tr></tbody></table>

<p><strong>계산 예</strong>  위 횟수는 가상 보정 자료다. 두 입력이 반반이면 평균 오분류율은 다음과 같다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msub><mi>P</mi><mrow><mrow><mi mathvariant="normal">e</mi><mi mathvariant="normal">r</mi><mi mathvariant="normal">r</mi></mrow></mrow></msub><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="false">&#x00028;</mo><mn>0.02</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mfrac><mrow><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo stretchy="false">&#x00028;</mo><mn>0.04</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mn>0.03</mn></mrow></math></div>

<p>공명광 한 광자의 에너지는 hf로 정해진다. 펄스 세기와 시간, 산란 횟수, 포획 깊이 등은 실제 제거 확률에 영향을 준다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1012.4387">Fuhrmanek et al. · Atom readout</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 두 원자를 연결하는 리드베리 봉쇄

<p><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 시작한다. A를 높은 들뜬상태 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>r</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>로 올린 뒤 B에 평소의 1→r 공명 펄스를 보낸다. 가까운 두 원자가 함께 들뜬 상태의 에너지는 상호작용으로 달라진다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/blockade-ko.svg' | relative_url }}" alt="두 원자를 연결하는 리드베리 봉쇄" /></figure>

<p>그림은 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>r</mi><mi>r</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>의 에너지가 올라가는 경우다. 이동량이 구동 폭보다 훨씬 크면 B는 거의 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에 남는다. 멀어져 이동량이 작아지면 같은 펄스로 다시 여기할 수 있다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 봉쇄를 이용해 부호를 바꾸는 다섯 펄스

<p>입력은 00 또는 10이다. 처음 B는 0이다. R은 진폭 평면에서 +45° 회전한다. 완전한 봉쇄와 위상 보정을 가정한다.</p>

<table><thead><tr><th>순서</th><th>조작</th><th>A가 0일 때</th><th>A가 1일 때</th></tr></thead><tbody><tr><td>①</td><td>B에 R</td><td>B는 +45°</td><td>B는 +45°</td></tr><tr><td>②</td><td>A의 1↔r 펄스</td><td>A는 0</td><td>A는 r</td></tr><tr><td>③</td><td>B의 2π 펄스</td><td>B의 1 성분만 부호 반전</td><td>봉쇄되어 변화 없음</td></tr><tr><td>④</td><td>②의 역펄스</td><td>A는 0, B는 −45°</td><td>A는 1, B는 +45°</td></tr><tr><td>⑤</td><td>B에 R</td><td>−45° + 45° = 0°</td><td>+45° + 45° = 90°</td></tr></tbody></table>

<p>봉쇄가 없으면 B의 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> 성분이 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>r</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>을 거쳐 −<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>로 돌아온다. 그 부호는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> 성분과의 상대위상이다.</p>

<p>⑤의 펄스가 그 차이를 0과 1로 바꾼다. ④에서 멈춰 B를 읽으면 두 조건 모두 반반이다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 큰 배열이 곧 더 좋은 컴퓨터일까?

<p>중성원자는 빛의 초점을 옮겨 배열을 바꿀 수 있다. 초전도 회로는 칩에 만든 결합 구조와 빠른 전자 제어를 쓴다. 같은 연산을 시켜야 속도와 정확도를 비교할 수 있다.</p>

<table><thead><tr><th>비교 기준</th><th>확인할 사항</th></tr></thead><tbody><tr><td>규모</td><td>포획한 원자 수와 실제로 연산에 쓴 수를 구분</td></tr><tr><td>연결과 시간</td><td>이동·대기·측정·재배열까지 포함한 실행 시간</td></tr><tr><td>오류</td><td>게이트 오류 외에 원자 손실과 판독 오류 포함</td></tr></tbody></table>

<p><strong>사례</strong>  칼텍의 6,100개 규모 원자 배열과 Willow의 105개 물리 큐비트는 서로 다른 실험의 수치다. 이 두 숫자로 어느 장치가 먼저 같은 계산을 정확히 끝낼지는 정할 수 없다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://www.caltech.edu/about/news/caltech-team-sets-record-with-6100-qubit-array">Caltech · Atom array</a> · <a href="https://quantumai.google/site-assets/downloads/willow-spec-sheet.pdf">Google · Willow</a></figcaption></figure>

<!-- lecture-page -->

## 회로 한 줄은 어떤 장치를 가리킬까?

<p>위쪽 선을 A, 아래쪽 선을 B라 하자. 왼쪽에 두 입력을 적고 오른쪽으로 시간을 따라간다. 여기서는 결과를 항상 AB 순서로 쓴다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/circuit-ko.svg' | relative_url }}" alt="회로 한 줄은 어떤 장치를 가리킬까?" /></figure>

<p>H는 A에만 작용한다. ●와 ⊕를 잇는 세로선은 두 큐비트가 함께 받는 CNOT 한 번이다. 끝의 계기 기호에서 두 이온의 형광을 읽는다.</p>

<p>한 선은 같은 큐비트의 시간 순서를 나타낸다. 이온이 왼쪽에서 오른쪽으로 이동하는 경로를 뜻하지 않는다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## X, Z, H를 진폭으로 계산하기

<p>입력을 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mi>a</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>이라고 쓰자. a와 b는 각각 0과 1에 붙은 진폭이다. 0 성분을 먼저 쓴다.</p>

<table><thead><tr><th>게이트</th><th>입력 (a, b)의 변화</th><th>작동 원리</th></tr></thead><tbody><tr><td>X</td><td>(b, a)</td><td>자리 교환</td></tr><tr><td>Z</td><td>(a, −b)</td><td>1의 부호 반전</td></tr><tr><td>H</td><td>((a+b)/√2, (a−b)/√2)</td><td>합과 차로 두 출력 생성</td></tr></tbody></table>

<p><strong>문제</strong>  <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에 Z와 H를 차례대로 적용하면 마지막 판독은 무엇일까?</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mtext>&#x000A0;</mtext><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mi>Z</mi></mrow></mover><mspace width="0.278em" /><mtext>&#x000A0;</mtext><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><msup><mi>a</mi><mi>&#x02032;</mi></msup><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x02212;</mo><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><mn>0</mn><mo>&#x0002C;</mo><mspace width="2em" /><msup><mi>b</mi><mi>&#x02032;</mi></msup><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><mn>1</mn></mrow><mrow><mn>2</mn></mrow></mfrac><mo>&#x0003D;</mo><mn>1</mn></mrow></math></div>

<p>H에서 0으로 가는 기여는 상쇄되고 1로 가는 기여는 보강된다. 1이 100%다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=gates">한 큐비트 게이트</a>　　 출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## 2 μs 펄스 하나가 H일까?

<p>준비한 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에 R을 가하면 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>가 된다. H도 같은 결과를 준다. 두 연산이 같다고 판단하려면 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> 입력도 같은 부호 규칙으로 비교해야 한다.</p>

<table><thead><tr><th>입력</th><th>R만 적용</th><th>Z 적용 후 R</th><th>H의 정의</th></tr></thead><tbody><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>첫 열의 두 출력을 한꺼번에 같은 전체 위상으로 보정할 수 없다. 입력 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에만 붙는 차이는 중첩에서 상대위상이 된다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>H</mi><mo>&#x0003D;</mo><msub><mi>R</mi><mi>y</mi></msub><mo stretchy="false">&#x00028;</mo><mi>&#x003C0;</mi><mo>&#x0002F;</mo><mn>2</mn><mo stretchy="false">&#x00029;</mo><mi>Z</mi></mrow></math></div>

<p>오른쪽 Z부터 적용한다. 이온에서는 기준 위상과 레이저 회전을, 초전도 회로에서는 기준 위상과 마이크로파 회전을 조합할 수 있다. 2 μs는 여기서 정한 이온 모형의 시간이다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1612.00858">McKay et al. · Virtual Z</a> · <a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/single-systems/quantum-information">IBM Quantum · Single systems</a></figcaption></figure>

<!-- lecture-page -->

## 두 큐비트의 진폭은 어떻게 붙일까?

<p>서로 독립적으로 준비한 A의 진폭이 (a,b), B의 진폭이 (c,d)라고 하자. 두 괄호에서 한 항씩 골라 곱하면 네 성분이 생긴다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mi>a</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo stretchy="false">&#x00028;</mo><mi>c</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>d</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>a</mi><mi>c</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>a</mi><mi>d</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mi>c</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mi>b</mi><mi>d</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<table><thead><tr><th>준비</th><th>0이 아닌 성분</th><th>각 확률</th></tr></thead><tbody><tr><td>A만 중첩, B는 0</td><td>00, 10</td><td>1/2</td></tr><tr><td>A만 중첩, B는 1</td><td>01, 11</td><td>1/2</td></tr><tr><td>둘 다 독립적으로 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>00, 01, 10, 11</td><td>1/4</td></tr></tbody></table>

<p>마지막 행에서 각 진폭은 (1/√2) × (1/√2) = 1/2이다. 크기를 제곱하면 1/4이다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## CNOT과 CZ의 조건 읽기

<p>A가 제어, B가 표적이다. A가 1인 성분에 CNOT은 B의 X를, CZ는 B의 Z를 적용한다. 이 과정에 A를 측정하는 단계는 없다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/controlled-ko.svg' | relative_url }}" alt="CNOT과 CZ의 조건 읽기" /></figure>

<table><thead><tr><th>입력</th><th>CNOT</th><th>CZ</th><th>B에 Z만 적용</th></tr></thead><tbody><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>B가 (0,1)이면 B는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>이다. 따라서 입력 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 B를 뒤집으면 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>으로 간다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## 마이너스는 어느 자리에 붙을까?

<p><strong>질문</strong>  B의 진폭이 (0,−1)로 바뀌면 B의 측정값도 −1이 될까?</p>

<p>0과 1은 기저의 이름이다. (0,−1)에서 첫 수는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>의 진폭, 둘째 수는 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>의 진폭이다. 여기서 허용한 기저 이름에는 −1이 없다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02297;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02297;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x02297;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<p>⊗는 두 큐비트의 상태를 결합하는 기호다. 스칼라 부호는 곱해진다. 두 번째 식에서는 두 마이너스가 상쇄된다.</p>

<p><strong>확인</strong>  CNOT은 −<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>을 어떻게 바꿀까? 제어 자리의 기저값이 1이므로 B를 뒤집고 계수 −1은 유지한다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a> · <a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## 다섯 펄스 뒤 부호까지 확인하기

<p>앞서 만든 리드베리 조작에서 B가 1로 시작할 때도 계산한다. A가 0이면 B는 R → Z → R, A가 1이면 R → R을 받는다.</p>

<table><thead><tr><th>입력</th><th>다섯 펄스의 출력</th><th>사전 보정 후 출력</th></tr></thead><tbody><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr><tr><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td>−<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td><td><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></td></tr></tbody></table>

<p>예를 들어 11에서 B의 진폭 화살표는 90°에서 시작해 두 번 45°씩 돈다. 180°에 도착하므로 B는 −<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>이다.</p>

<p><strong>보정</strong>  가장 먼저 B에 봉쇄 없는 2π 펄스를 준다. 입력의 B가 1인 두 행에만 −1이 생겨 뒤의 마이너스와 상쇄된다. 이제 네 진폭 모두 표준 CNOT과 일치한다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 같은 회로, 다른 제어 장치

<p><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 A를 같은 부호의 중첩으로 만든 뒤 CNOT을 적용한다. 첫 조작은 이 입력에서 R로 구현할 수 있다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/implement-ko.svg' | relative_url }}" alt="같은 회로, 다른 제어 장치" /></figure>

<table><thead><tr><th>연산</th><th>이온 트랩</th><th>중성원자</th></tr></thead><tbody><tr><td>한 자리 조작</td><td>공명 레이저 회전</td><td>선택광과 공명 구동</td></tr><tr><td>두 자리 연산</td><td>공동 진동을 매개로 얽힘 생성, 단일 회전 조합</td><td>리드베리 봉쇄와 부호 보정</td></tr><tr><td>측정</td><td>위치별 형광</td><td>선택 제거 후 촬영</td></tr></tbody></table>

<p>같은 기호라 해도 물리적 펄스의 개수와 길이는 장치마다 다르다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://arxiv.org/abs/1308.3096">Schindler et al. · Trapped ions</a> · <a href="https://arxiv.org/abs/0907.5552">Isenhower et al. · Neutral atom CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 얽힌 상태를 만드는 가장 짧은 예

<p><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 A에 H를 적용한다. 이어서 A가 1인 성분에만 B를 뒤집는다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>H</mi><mi>A</mi></msub></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<p>두 번째 식의 오른쪽은 하나의 A 상태와 하나의 B 상태를 곱한 형태로 쓸 수 없다. 두 이온이 이렇게 분리되지 않는 순수 상태를 얽힌 상태라고 한다.</p>

<p><strong>이유</strong>  00과 11의 계수 ac와 bd가 모두 0이 아니려면 a, b, c, d가 전부 0이 아니어야 한다. 그러면 01과 10의 계수 ad와 bc도 사라질 수 없다.</p>

<p><strong>판독</strong>  각 이온은 반반이다. A가 어두운 사진을 고르면 B도 항상 어둡다. 이 사진 통계만으로는 어떤 방법으로 준비했는지 결정할 수 없다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## 네 확률이 모두 25%여도 얽힐 수 있을까?

<p>두 이온을 각각 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>로 준비한다. CZ를 통과시키면 11 성분의 부호만 바뀐다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<p>A가 0인 항에는 B의 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>, A가 1인 항에는 B의 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>가 연결된다. 공통인 B 상태를 묶어낼 수 없다. 바로 읽으면 네 결과가 25%씩이어도 이미 얽혀 있다.</p>

<p><strong>확인</strong>  B에만 H를 추가하면 각각 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>과 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>로 바뀌어 00과 11만 남는다. 처음 B를 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>으로 고정했다면 CZ가 바꿀 11 성분이 없어 얽히지 않는다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=cz">CZ와 얽힘</a>　　 출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## 00과 11이 반반이면 충분할까?

<p>동전으로 00 또는 11을 골라 준비한 경우와 두 성분의 부호가 같은 얽힘을 비교한다. 각 열은 새로 준비하고 그 단계까지만 조작한 별도의 실험이다.</p>

<table><thead><tr><th>준비</th><th>바로 읽기</th><th>CNOT 뒤</th><th>CNOT 뒤 A에 R 추가</th></tr></thead><tbody><tr><td>동전</td><td>00, 11 반반</td><td>00, 10 반반</td><td>00, 10 반반</td></tr><tr><td>얽힘</td><td>00, 11 반반</td><td>00, 10 반반</td><td>10만 관측</td></tr></tbody></table>

<p><strong>동전</strong>  각 시행에서 R에 들어가는 A는 0 또는 1 중 하나다. 어느 쪽도 마지막에 1이 나올 확률은 1/2이다.</p>

<p><strong>얽힘</strong>  CNOT 뒤에는 두 성분이 위상을 유지한 채 남아 있다. R을 거쳐 00으로 오는 두 기여가 상쇄된다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>R</mi><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo>&#x0002B;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo></mrow><mn>2</mn></mfrac><mo>&#x0003D;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<p>한 번 10이 나와도 두 모형이 모두 가능하다. 동전 모형에서 독립적으로 열 번 연속 10이 나올 확률은 1/1,024다.</p>

<figure class="qa-links"><figcaption>출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/multiple-systems/quantum-information">IBM Quantum · Multiple systems</a></figcaption></figure>

<!-- lecture-page -->

## CNOT이 한 번뿐이면 왜 네 결과가 나올까?

<p><math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>에서 A에 R, CNOT 한 번, A에 R을 적용한 뒤 측정한다. 마지막 R 직전 상태는 (<math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> + <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>)/√2이다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/branches-ko.svg' | relative_url }}" alt="CNOT이 한 번뿐이면 왜 네 결과가 나올까?" /></figure>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mi>&#x003C8;</mi><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0003D;</mo><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>01</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<p>A가 0인 두 기여는 00과 01로 갈라져 B의 값이 다르다. 서로 상쇄될 수 없다. 각 결과의 확률은 1/4이고 A가 어두울 확률은 1/4 + 1/4 = 1/2이다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=interf">두 번째 CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 두 번째 CNOT을 넣으면 무엇이 합쳐질까?

<p>A의 첫 R에 위상 φ를 준다. CNOT을 두 번 거친 뒤 B는 0으로 돌아온다. 마지막 R의 위상은 고정한다. 이 모형에서 10으로 도달하는 두 기여는 각각 1/2과 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup><mo>&#x0002F;</mo><mn>2</mn></mrow></math>이다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mi>P</mi><mo stretchy="false">&#x00028;</mo><mn>10</mn><mo stretchy="false">&#x00029;</mo><mo>&#x0003D;</mo><msup><mrow><mo stretchy="true" fence="true" form="prefix">&#x0007C;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><msup><mi>e</mi><mrow><mi>i</mi><mi>&#x003D5;</mi></mrow></msup></mrow><mn>2</mn></mfrac><mo stretchy="true" fence="true" form="postfix">&#x0007C;</mo></mrow><mn>2</mn></msup><mo>&#x0003D;</mo><mfrac><mrow><mn>1</mn><mo>&#x0002B;</mo><mi>cos</mi><mi>&#x003D5;</mi></mrow><mn>2</mn></mfrac></mrow></math></div>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/phasecurve-ko.svg' | relative_url }}" alt="두 번째 CNOT을 넣으면 무엇이 합쳐질까?" /></figure>

<p>90°에서 두 화살표는 직각이다. 길이 제곱은 1/4 + 1/4 = 1/2이다. 한편 두 번째 CNOT을 빼면 10과 11로 갈라져 A가 1일 확률은 모든 φ에서 1/2이다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=interf">두 번째 CNOT</a></figcaption></figure>

<!-- lecture-page -->

## 측정 기록을 버리면 간섭이 돌아올까?

<p>A에 R, CNOT 한 번, A에 R을 적용했다. 이어서 B를 측정하거나 그대로 둔다. 끝으로 B에 R을 가하고 두 이온을 읽는다. 입력은 항상 00이다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/mid-ko.svg' | relative_url }}" alt="측정 기록을 버리면 간섭이 돌아올까?" /></figure>

<p><strong>측정 없음</strong>  B의 두 기여가 다시 만나 01과 10에서 상쇄된다. 00과 11만 각각 50% 남는다.</p>

<p><strong>B를 판독한 뒤 기록 폐기</strong>  두 경로를 구별한 정보가 측정 장치에 남았다. 두 결과에 대한 확률을 평균하면 00, 01, 10, 11이 각각 25%다.</p>

<p>따라서 이상적인 두 조건만 비교할 때 01 또는 10은 중간 판독을 가리킨다. 00 하나로는 구별할 수 없다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=mid">중간 측정</a></figcaption></figure>

<!-- lecture-page -->

## B만 읽었을 때 A에 남는 것

<p>직전 실험에서 B의 중간 판독 직전 상태를 B의 값에 따라 묶자. 이번에는 B를 읽은 뒤 B에 펄스를 더 주지 않는다. A에만 R을 한 번 더 가한다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false">&#x00028;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false">&#x00028;</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo stretchy="false">&#x00029;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><mn>2</mn></mrow></mfrac></mrow></math></div>

<table><thead><tr><th>중간 기록</th><th>A에 남은 진폭의 각도</th><th>A에 R을 더한 결과</th></tr></thead><tbody><tr><td>B = 0</td><td>45°</td><td>90° → 1</td></tr><tr><td>B = 1</td><td>135°</td><td>180° → 0</td></tr></tbody></table>

<p>B가 밝은 시행만 고른다면 A는 항상 1이다. B의 기록을 구분하지 않으면 A가 1일 확률은 50%다.</p>

<p><strong>조건 변경</strong>  중간에 A도 읽고 A의 기록만 지웠다면 A의 두 성분 사이의 간섭이 사라진다. B가 밝은 시행에서도 추가 R 뒤 A는 반반이다.</p>

<!-- lecture-page -->

## 측정값으로 다음 펄스를 고르기

<p>앞의 실험에서 B의 측정값을 같은 시행의 제어기로 보낸다. A의 위상이 유지되는 동안 제어기는 B의 값에 맞춰 마지막 펄스의 위상을 고른다. 이를 피드포워드라고 한다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/feed-ko.svg' | relative_url }}" alt="측정값으로 다음 펄스를 고르기" /></figure>

<table><thead><tr><th>B의 값</th><th>A의 시작 각</th><th>마지막 회전</th><th>A의 결과</th></tr></thead><tbody><tr><td>0</td><td>45°</td><td>+45°</td><td>90° → 1</td></tr><tr><td>1</td><td>135°</td><td>−45°</td><td>90° → 1</td></tr></tbody></table>

<p>두 번째 경우에는 펄스의 위상을 180° 바꾸어 회전 방향을 반대로 한다. B의 기록을 정확히 읽고 제때 반영하면 모든 시행에서 A가 1이다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=feed">피드포워드</a></figcaption></figure>

<!-- lecture-page -->

## 같은 게이트를 다른 순서로 적용하기

<p>처음 상태는 00이다. H는 A에만 작용한다. CNOT을 적용하는 바로 그 순간에 A가 어느 기저 성분을 갖는지 확인한다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/order-ko.svg' | relative_url }}" alt="같은 게이트를 다른 순서로 적용하기" /></figure>

<p><strong>H가 먼저</strong>  00과 10이 만들어진 뒤 10이 11로 간다. 00과 11이 반반이며 두 큐비트가 얽혀 있다.</p>

<p><strong>CNOT이 먼저</strong>  입력 00에서는 B가 뒤집히지 않는다. 이후 H는 00과 10만 만든다. B는 항상 0이다.</p>

<p>이처럼 순서를 바꾸면 결과가 달라질 수 있는 두 연산은 서로 교환하지 않는다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=order">순서와 역연산</a>　　 출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

<!-- lecture-page -->

## 얽힘을 풀고 처음 상태 복원하기

<p>양말을 신고 신발을 신었다면 신발부터 벗는다. 회로에서도 마지막 조작부터 역연산을 가한다. H와 CNOT은 각각 한 번 더 적용하면 자신을 되돌린다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/undo-ko.svg' | relative_url }}" alt="얽힘을 풀고 처음 상태 복원하기" /></figure>

<p><strong>문제</strong>  처음 상태를 10으로 바꾸면 00으로 돌아갈까? 중간에 측정은 없다.</p>

<p><strong>풀이</strong>  연속한 CNOT 두 번이 취소된다. A에는 H 두 번만 남아 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> → <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math> → <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>이 된다. B는 처음의 0으로 돌아가 10이 100%다.</p>

<p>일반적인 가역 회로에서는 각 게이트의 역연산을 역순으로 적용한다. 모든 게이트가 자기 자신의 역연산인 것은 아니다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=order">순서와 역연산</a>　　 출처　<a href="https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.QuantumCircuit#inverse">IBM Quantum · Inverse circuits</a></figcaption></figure>

<!-- lecture-page -->

## B를 조작하면 어느 이온의 형광이 달라질까?

<p><strong>종합 문제</strong>  두 이온을 10으로 준비한다. 바로 앞 회로의 두 CNOT 사이에 B의 Z 한 개만 추가한다. 두 이온의 형광은 맨 끝에서 함께 읽는다.</p>

<figure><img src="{{ '/assets/courses/quantum-algorithms/fig/final-ko.svg' | relative_url }}" alt="B를 조작하면 어느 이온의 형광이 달라질까?" /></figure>

<p><strong>예측 순서</strong>  ① 직후 음수 부호가 어디에 있는지 표시한다. ②와 ④에서는 A가 1인 항의 B만 뒤집는다. ③에서는 B가 1인 항의 부호만 바꾼다.</p>

<p>Z 자체는 측정 확률을 바꾸지 않는다. 마지막 H가 두 진폭의 합과 차를 만들 때 어느 쪽이 상쇄될지 먼저 생각해 보자.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=final">가운데 게이트</a></figcaption></figure>

<!-- lecture-page -->

## 부호가 바뀌는 지점 찾기

<p>A가 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>1</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>이므로 첫 H에서 생긴 10 항은 음수다. 첫 CNOT은 부호를 그대로 둔 채 10을 11로 옮긴다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>H</mi><mi>A</mi></msub></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<p>B의 Z가 기존의 −1에 −1을 한 번 더 곱한다. 두 번째 CNOT이 B를 0으로 돌려놓으면 A에는 두 양의 진폭이 남는다.</p>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>Z</mi><mi>B</mi></msub></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>11</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><mrow><mi mathvariant="normal">C</mi><mi mathvariant="normal">N</mi><mi mathvariant="normal">O</mi><mi mathvariant="normal">T</mi></mrow></mrow></mover><mspace width="0.278em" /><mfrac><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mo>&#x0002B;</mo><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>10</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow><mrow><msqrt><mrow><mn>2</mn></mrow></msqrt></mrow></mfrac></mrow></math></div>

<div class="qa-equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x0002B;</mo><msub><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mi>A</mi></msub><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>0</mn><msub><mo stretchy="false" lspace="0" rspace="0">⟩</mo><mi>B</mi></msub><mspace width="0.278em" /><mover><mrow><mi>&#x027F6;</mi></mrow><mrow><msub><mi>H</mi><mi>A</mi></msub></mrow></mover><mspace width="0.278em" /><mo stretchy="false" lspace="0" rspace="0">|</mo><mn>00</mn><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math></div>

<p><strong>판독</strong>  두 이온 모두 밝다. Z를 생략하면 A는 마지막 H 직전에 <math xmlns="http://www.w3.org/1998/Math/MathML" display="inline"><mrow><mo stretchy="false" lspace="0" rspace="0">|</mo><mo>&#x02212;</mo><mo stretchy="false" lspace="0" rspace="0">⟩</mo></mrow></math>이므로 A만 어둡다. 두 경우의 차이는 B와 A를 다시 연결하는 두 번째 CNOT을 거쳐 A에서 보인다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=final">가운데 게이트</a></figcaption></figure>

<!-- lecture-page -->

## 마지막 질문, Z를 CZ로 바꾸면

<p>③ 바로 전의 두 성분은 00과 11이다. 어떤 게이트가 항상 같다고 가정하기 전에 두 게이트가 서로 다르게 작용하는 성분부터 찾는다.</p>

<table><thead><tr><th>성분</th><th>③ 직전 진폭</th><th>B의 Z 통과 후</th><th>CZ 통과 후</th></tr></thead><tbody><tr><td>00</td><td>+1/√2</td><td>+1/√2</td><td>+1/√2</td></tr><tr><td>01</td><td>0</td><td>0</td><td>0</td></tr><tr><td>10</td><td>0</td><td>0</td><td>0</td></tr><tr><td>11</td><td>−1/√2</td><td>+1/√2</td><td>+1/√2</td></tr></tbody></table>

<p>01의 부호는 B의 Z만 바꾼다. 그 진폭은 ③ 직전에 0이므로 ③ 직후의 상태가 두 회로에서 완전히 같다. 이후 연산도 같아 둘 다 최종 00의 확률이 100%다.</p>

<p><strong>회로 해석의 기준</strong>  입력을 적고, 0이 아닌 성분을 찾고, 각 게이트를 거치며 계수의 위치와 부호를 추적한다. 마지막에 같은 결과로 가는 진폭을 더하고 그 크기를 제곱한다.</p>

<figure class="qa-links"><figcaption>웹 실험　<a href="{{ '/assets/courses/quantum-algorithms/lab.html' | relative_url }}?lang=ko&amp;lab=final">가운데 게이트</a>　　 출처　<a href="https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/circuits">IBM Quantum · Circuits</a></figcaption></figure>

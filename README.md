# Mikael Asfaw

**Founder & Chief Engineer | Edge Systems, Embedded Compute & Multimodal AI | 19+ Patents**

San Carlos, California · [Ekhos-Phos](https://ekhosphos.com/) · [LinkedIn](https://www.linkedin.com/in/mikael-asfaw-72723a2b/) · [GitHub](https://github.com/mikaellum)

---

## Summary

Founder and chief engineer building system-level edge-AI hardware for assistive technology and physical security—multimodal perception, embedded compute, sensor fusion, and on-device auditory guidance. Transitioning from a decade of production audio/acoustics at Apple, Google, Meta, Snap, Waymo, Tesla, Alarm.com, and 1X into embedded vision, FPGA DSP, inertial sensing, and edge-AI architecture. Inventor on 19+ pending and granted U.S. patent matters.

**What we’re building now.** At [Ekhos-Phos](https://ekhosphos.com/), multimodal edge-AI hardware and engineering infrastructure for assistive technology, physical security, and intelligent sensing. Product and system details remain private; selected inventions are under pending U.S. patent filings.

**How the technical foundation is expanding.** Part-time Dartmouth M.Eng. work deepens the stack into MIPI CSI-2 camera pipelines, Sobel edge detection, AXI-Stream I2S/FIR DSP, SPI IMU calibration, UART-to-BLE telemetry, CNN/U-Net perception, GAN transfer, and edge-AI system architecture. Those capabilities feed the company work above—and strengthen every tool in this repository.

This site centers on **R&D tools and projects**: practical methods for prototyping, measuring, and validating audio, sensing, and embedded systems.

---

## Capabilities & Skills

| Domain | Capabilities |
|--------|----------------|
| Audio & Acoustics | Transducer design, microphone arrays, loudspeakers, spatial audio, beamforming, direction of arrival, echo control, acoustic measurement and validation |
| Vision, Sensors & Edge | MIPI CSI-2 / D-PHY, SCCB / I2C camera control, AXI4-Stream video, FPGA camera pipelines, Gaussian blur / Sobel edge detection, RGB / HDMI, SPI IMU bring-up, sensor calibration, multimodal perception, edge-AI system architecture |
| Embedded Systems & FPGA DSP | Embedded Linux, real-time signal processing, VHDL, I2S audio, AXI-Stream / AXI FIFOs, fixed-point FIR, SPI / UART / USART / I2C, ADC, GPIO, BTLE / Nordic UART Service, ESP32-C3, STM32, hardware/software bring-up |
| On-Device Intelligence | CNNs with GAP heads, U-Net segmentation, bounding-box regression, DCGAN transfer and sample-efficient GAN training, compact / small language model concepts at the edge, TensorFlow / KerasTuner, evaluation under constrained compute, power, and model size |
| Programming, ML & Data | Python, C, C++, VHDL, MATLAB, TensorFlow, NumPy, Pandas, SciPy, scikit-learn, librosa, statistical analysis and manufacturing analytics |
| Modeling & Hardware | Git, Xilinx Vitis/Vivado, FPGA platforms, Raspberry Pi, STM32, COMSOL, SPICE, SolidWorks, FEA, oscilloscopes, logic analyzers |

---

## R&D Tools & Projects

### Table of Contents
- [Audio Test App](#audio-test-app)
- [Loudspeaker LPM Simulation Tool](#loudspeaker-lpm-simulation-tool)
- [Loudspeaker Magnetics Simulation Tool](#loudspeaker-magnetics-simulation-tool)
- [Dartmouth Graduate Studies](#dartmouth-graduate-studies)
  - [Embedded Systems, FPGA Audio DSP, and Machine Vision](#embedded-systems-fpga-audio-dsp-and-machine-vision)
  - [Machine Learning](#machine-learning)
  - [Deep Learning](#deep-learning)
  - [Capstone Project — Mobile ECG Device](#capstone-project--mobile-ecg-device)

---

### Audio Test App

Python measurement toolkit—and browser dashboard—for loudspeaker and audio-system validation on real hardware. Highlights include:

- **Stimulus generation** — noise and exponential sweeps for system excitation
- **Play / record** — drive an output while capturing from selected input devices (or record alone)
- **Loudspeaker characterization** — frequency response, distortion, and related impulse-response views from sweep captures
- **Microphone tests** — DUT mic measurements against a reference path, with optional speaker flattening so the mic—not the playback chain—is what you score
- **Microphone calibration** — convert digital levels to SPL using a known calibrator tone
- **Speaker equalization** — measure-and-correct workflows to flatten a reference loudspeaker for cleaner mic work
- **Speech quality (MOS)** — non-intrusive MOS-style scoring on speech WAV files (no clean reference transcript required)
- **Capture analysis** — waveform, spectrum, spectrogram, and level statistics on recorded takes

Runs on lab benches and remote hosts (including Raspberry Pi-class deployments). Implementation details are proprietary.

**Demo:** [Audio Test App on YouTube](https://youtu.be/wznU3M3sZ4A)

[![Audio Test App Demo](https://img.youtube.com/vi/wznU3M3sZ4A/hqdefault.jpg)](https://youtu.be/wznU3M3sZ4A)

<details>
<summary><strong>Stills</strong></summary>

![Farina Sweep](images/audio-test-app-still.png)

</details>

---

### Loudspeaker LPM Simulation Tool

Browser-based loudspeaker linear-parameter (LPM) simulator for comparing two driver/system designs side by side before hardware builds. Highlights include:

- **Dual-system compare** — edit two loudspeakers in parallel and see differences immediately
- **Enclosure types** — closed-back, bass-reflex, and passive-radiator models per speaker
- **Response plots** — frequency response (SPL), cone excursion, impedance, and port velocity / passive-radiator excursion
- **Derived constants** — design quantities such as `Vas`, `fs`, `Qts`, `BL`, sensitivity, thermal limits, and related enclosure/port parameters
- **Interactive dashboard** — live plots and a calculated-constants table as parameters change

Runs locally or on remote hosts (including Raspberry Pi-class deployments). Implementation details are proprietary.

**Demo:** [Loudspeaker LPM on YouTube](https://youtu.be/L7mohlv033o)

[![Loudspeaker LPM Demo](https://img.youtube.com/vi/L7mohlv033o/hqdefault.jpg)](https://youtu.be/L7mohlv033o)

<details>
<summary><strong>Stills</strong></summary>

![Simulator](images/loudspeaker-lpm-app-still.png)

</details>

---

### Loudspeaker Magnetics Simulation Tool

Finite-element magnetics workflow for loudspeaker motor design—iterate the magnetic circuit from geometry before cutting metal. Highlights include:

- **Voice-coil geometry** — turn count, DC resistance, dimensions, and moving mass from wire and bobbin inputs
- **Motor force factor** — estimate `BL` and related electromotive properties from pole, magnet, and coil layout
- **Mass & packaging** — motor mass and volume for system-level trade studies
- **Field visualization** — flux-density heat maps of the motor domain
- **Stroke behavior** — non-linear `BL(x)` curves across excursion for motor linearity checks

Implementation details are proprietary.

**Demo:** [Loudspeaker Magnetics on YouTube](https://youtu.be/Q52E0_ZDnZ0)

[![Loudspeaker Magnetics Demo](https://img.youtube.com/vi/Q52E0_ZDnZ0/hqdefault.jpg)](https://youtu.be/Q52E0_ZDnZ0)

<details>
<summary><strong>Stills</strong></summary>

![Motor Design](images/loudspeaker-magnetics-app-still.png)

</details>

---

### Dartmouth Graduate Studies

Part-time M.Eng. Computer Engineering work spanning embedded bring-up, FPGA audio DSP and machine vision, classical ML, and a deep-learning sequence in classification, segmentation/detection, and generative models.

In plain language, these projects explore how to make small computers sense the physical world, understand audio and images, and make useful decisions without relying on a large cloud server. The work progresses from connecting sensors and building real-time hardware pipelines to training compact AI models and combining those skills in a portable ECG capstone.

#### Embedded Systems, FPGA Audio DSP, and Machine Vision

This section is about teaching small, specialized computers to work directly with real-world signals. The projects read motion sensors, process live audio, and turn a camera feed into a real-time vision system. They also show how the finished hardware was measured and tested to confirm that it behaved as intended.

**STM32F042 Nucleo**

The STM32 work builds the fundamentals of a sensor-based embedded device: reading inputs, controlling outputs, communicating with other devices, and doing useful calculations with limited memory and processing power. A small development board was used to collect motion data, filter it, and send it wirelessly for viewing on another device.

- **Toolchain & debug** — J-Link / GDB bring-up, firmware flash, and VS Code remote debug workflows
- **GPIO & instrumentation** — LED I/O characterization with WaveForms scope / wavegen; breadboard probing of MCU pins
- **USART** — alternate-function pin mux, interrupt-driven RX callbacks, and `printf`-style host logging
- **Clocks, SysTick & PWM** — internal clock configuration, exception/callback patterns, PWM duty-cycle control, RC filtering, and LED dimming
- **ADC & sampling** — sample-time / input-impedance tradeoffs, interrupt and **DMA** capture paths, Nyquist checks, timer-triggered sampling, and digital filtering
- **SPI sensing** — LIS3DH accelerometer over SPI with logic-analyzer decode, interrupt-driven acquisition, and orientation plots
- **BTLE bridge** — UART-to-BTLE character loopback and streaming accelerometer data to a web device CLI
- **Fixed-point DSP** — moving-average → fixed-point FIR, offset/scale calibration in Q-format, plus code-size and processing-time tradeoffs vs. floating point

<details>
<summary><strong>Stills</strong></summary>

![Nucleo bench setup](images/stm32-nucleo-bench-setup.jpg)

![SPI LIS3DH logic decode](images/stm32-nucleo-spi-lis3dh.jpg)

![Accelerometer free-rotation](images/stm32-nucleo-accel-orientation.jpg)

![Fixed-point calibrated accel UART](images/stm32-nucleo-fixed-point-accel.png)

</details>

**Xilinx Zynq — AXI-Stream I2S audio DSP**

This project creates a live digital-audio path inside an FPGA—a chip whose internal hardware can be configured for a specific job. Audio enters the board, passes through selectable filters that change which frequencies are heard, and plays back in real time. Bench measurements and listening tests were used to verify clean operation.

- **AXI-Stream I2S wrappers** — VHDL transmitter / receiver with RTL schematics, testbenches, and timing closure through metastability fixes in the I2S path
- **Streaming datapath** — dual AXI-Stream FIFOs between record and play paths, wired with PS, AXI IIC (codec control), and an Integrated Logic Analyzer for on-chip debug
- **Hardware audio pass-through** — AD3 scope validation of clean sine pass-through (matched frequencies, no glitches) plus time- and frequency-domain loopback / noise-floor checks
- **Selectable FIR filters** — button-selected low-pass, high-pass, band-pass, and band-stop FIR blocks (per audio channel) inserted between record and play FIFOs
- **System verification** — spectrum sweeps, two-tone scope captures, Bode / attenuation plots, and real music/speech listening checks across all four filter modes

<details>
<summary><strong>Stills</strong></summary>

![Vivado Zynq I2S + FIR block design](images/fpga-zynq-i2s-fir-block-design.png)

![AXI-Stream I2S simulation](images/fpga-axis-i2s-sim-waveform.png)

![AD3 audio pass-through](images/fpga-ad3-audio-passthrough.png)

![Spectrum sweep passthrough](images/fpga-spectrum-sweep-passthrough.png)

![FIR filter Bode (dB)](images/fpga-fir-bode-db.png)

</details>

**Xilinx Zynq — FPGA-based machine vision (Pcam 5C)**

This project connects a camera directly to an FPGA and displays the live picture over HDMI. The hardware can show the original image, a simplified grayscale view, or an edge-detected view that highlights object boundaries. It demonstrates the kind of fast, local vision processing used in robotics, inspection, and other edge-computing systems.

- **Camera → HDMI pass-through** — Digilent **Pcam 5C** (OmniVision **OV5640**) on Zybo Z7-20; Vivado hardware + Vitis C++ bring-up to drive live camera output over HDMI (timing/constraint fixes for a clean display image)
- **Sensor datapath tracing** — photons → CIS / ADC → **MIPI CSI-2** / **D-PHY** → SCCB camera control → AXI4-Stream video transport (VDMA, demosaic, timing) → RGB/DVI → HDMI
- **Real-time edge detection** — hardware `blur_edge_detect` path with BRAM line buffers, 3×3 windowing, **Gaussian blur**, and **Sobel** Gx/Gy edge maps; board switches (SW2 / SW3) toggle live among raw, grayscale/Gaussian, and Sobel edge-detect HDMI output
- **Latency & resources** — block-level transient and steady-state latency estimates (e.g. ~51 µs end-to-end at 150 MHz / 1920-wide / 3×3 kernels) plus post-implementation utilization and power context on the Zynq fabric

<details>
<summary><strong>Stills</strong></summary>

![Zybo Pcam HDMI passthrough](images/fpga-vision-zybo-pcam-hdmi-passthrough.png)

![Grayscale / Gaussian and Sobel outputs](images/fpga-vision-grayscale-and-sobel.png)

![Sobel edge-detect HDMI output](images/fpga-vision-sobel-hdmi-output.png)

![Pcam to HDMI signal flow](images/fpga-vision-pcam-hdmi-signal-flow.jpg)

![Pcam HDMI Vivado block design](images/fpga-vision-pcam-hdmi-block-design.jpg)

![Pcam signal tracing](images/fpga-vision-pcam-signal-tracing.jpg)

![Edge-detect architecture](images/fpga-vision-edge-detect-architecture.jpg)

![Edge-detect Vivado block design](images/fpga-vision-edge-detect-block-design.jpg)

</details>

#### Machine Learning

This project teaches a computer to estimate a song's genre from a short audio clip. Instead of listening as a person would, the models compare measurable traits such as rhythm, tone, and frequency content. The experiment used both a neural network and a support-vector machine; performance was modest because the test clips mixed multiple genres and contained substantial noise.

Technically, the classifiers were built with TensorFlow and SVM models using audio features extracted with librosa. F1 settled around 0.41–0.47 on the noisy multi-genre mashup dataset.

<details>
<summary><strong>Architecture & results</strong></summary>

**Requirements:** Python 3.12.2, numpy, pandas, pickle, scikit-learn, tensorflow, librosa

Trained ~100 epochs (accuracy ~0.96, loss ~0.194 on training metrics).

![TensorFlow Neural Network Architecture](images/tf_architecture.png)

![TensorFlow Confusion Matrix](images/tf_NN_Confusion_matrix.jpg)

![SVM Confusion Matrix](images/SVM_Confusion_matrix.jpg)

</details>

#### Deep Learning

This sequence moves through three increasingly complex computer-vision tasks: recognizing what is in an image, locating the important parts of that image, and generating new images. The emphasis was on making the models compact enough for devices with limited storage and compute, then measuring where each approach worked well and where it did not.

**Image classification (cats vs dogs)**

The first model answers a simple question: does a picture contain a cat or a dog? The final version was both more accurate and dramatically smaller than the initial approach, showing that a carefully designed model can do more with fewer resources.

- Four-block CNN with **GlobalAveragePooling2D** instead of Flatten, tuned with KerasTuner (Adam, mild Dropout / L2)
- Tuned GAP model: **92.0%** test accuracy, precision / recall / F1 **~0.92**, ROC AUC **0.975** on 3,752 held-out images
- Saved model **~2.8 MB** (~240k params) vs an earlier Flatten CNN at **~98 MB** and ~86.5% test accuracy
- Data cleanup for corrupt JPEGs; EarlyStopping so train/val curves stayed aligned

<details>
<summary><strong>Stills</strong></summary>

![Cats vs dogs training samples](images/dl-101-cats-dogs-samples.jpg)

![Tuned GAP accuracy curves](images/dl-101-tuned-accuracy-curves.jpg)

![Optimized CNN confusion matrix](images/dl-101-confusion-matrix.jpg)

![Optimized CNN ROC curves](images/dl-101-roc-curves.jpg)

</details>

**Image segmentation, crop bootstrapping, and bounding boxes**

The next models go beyond naming the animal and identify where it appears in the picture. One marks the animal's shape at the pixel level, while another draws a box around its head. Those locations can then be used to create cleaner training images for later projects.

- Tiny **U-Net** (538k params, ~2.1 MB) over FCN / larger U-Net after KerasTuner; pixel accuracy **0.883**, pet/background AUC **~0.976**, mean mask IoU **0.808**, AP@0.50 **0.949**
- Used the segmenter to crop ~24.9k Cat/Dog images (pet + border foreground, 8% box padding) for later stages
- Box regressor on Oxford-IIIT Pet XML **head** boxes: head attached to the last **spatial** feature map (not GAP), two-stage freeze then fine-tune
- Mean IoU **0.538** (recall@0.50 **0.640**) vs ~0.22 for sliding-window + classifier; flip TTA + segmenter mask clamp raised mean IoU to **0.563** / AP@0.50 **0.687** with no retraining

<details>
<summary><strong>Stills</strong></summary>

![Tuned U-Net training curves](images/dl-102-unet-tuner-curves.jpg)

![Segmenter pixel confusion matrix](images/dl-102-segmenter-confusion.jpg)

![Segmenter ROC curves](images/dl-102-segmenter-roc.jpg)

![Segmenter-guided Cat/Dog crops](images/dl-102-bootstrapped-crops.jpg)

![Head bounding-box predictions vs XML ground truth](images/dl-102-bbox-predictions.jpg)

</details>

**GANs and transfer learning**

This project trains an AI system to create new cat and dog faces. It also tests transfer learning: starting the dog model with knowledge learned from cats instead of beginning from scratch. The transferred model reached recognizable results more quickly, although image quality still had room to improve.

- 128×128 RGB **DCGAN** (latent dim 100; G ~2.15M params, D ~741k): upsample+Conv generator, strided-conv discriminator, one-sided label smoothing and instance noise
- Cat GAN: FID **167.8** after 100 epochs; recognizable faces from blob-like early grids
- Cat→dog transfer (10-epoch warmup + 50-epoch fine-tune, ~9 min) reached FID **281.9** vs scratch-dog FID **351.3** (~21 min)—faster usable faces, with a stronger transferred discriminator (D(fake) 0.12 vs 0.31)

<details>
<summary><strong>Stills</strong></summary>

![Generated cats at epoch 5](images/dl-201-cats-epoch-5.jpg)

![Generated cats at epoch 100](images/dl-201-cats-epoch-100.jpg)

![Cat GAN loss, SSIM, and FID](images/dl-201-cat-gan-metrics.jpg)

![Scratch dog GAN at epoch 100](images/dl-201-dogs-scratch-epoch-100.jpg)

![Transfer dog GAN after fine-tune](images/dl-201-dogs-transfer-epoch-50.jpg)

![Scratch vs transfer losses and SSIM](images/dl-201-scratch-vs-transfer.jpg)

</details>

**Sample-efficient GAN optimization**

The final generative-AI project asks how much useful image generation is possible with less training data and computation. Several approaches were compared carefully, and the work also documented a valuable negative result: adding more varied images did not automatically make the model better.

- Ranked goals: fewer target samples, then size/latency, without collapsing quality; evaluate on FID, SSIM diversity, and grids—not adversarial loss
- Task 1: 25% AFHQ dog **YOLO face crops**, hinge loss, spectral-normalized D, DiffAugment, mixed cat-G / dog-D transfer; restored epoch **32** (not the last epoch) at FID **241.47** vs Project 201 transfer FID **251.22**, same 2.15M generator, **~0.70 ms/image**
- Historical BCE runs: 474 images beat ~1,185 on FID, so more target data was not treated as an automatic upgrade
- Task 2: full Oxford-IIIT Pet photos (pose/background in frame); YOLO “face” crops abandoned after inspection. Best quantitative run was a short **fresh-D**, fully unfrozen Stage-3 diagnostic (FID **273.53**), not a long transferred tuner

<details>
<summary><strong>Stills</strong></summary>

![YOLO-cropped AFHQ dog faces](images/dl-202-yolo-dog-faces.jpg)

![Task 1 restored generator samples](images/dl-202-task1-generated-dogs.jpg)

![Task 1 hinge transfer FID and losses](images/dl-202-task1-metrics.jpg)

![Full-image Oxford dog distribution](images/dl-202-oxford-full-images.jpg)

![Task 2 fresh-D diagnostic samples](images/dl-202-task2-diagnostic-samples.jpg)

</details>

#### Capstone Project — Mobile ECG Device

The capstone brings the program's embedded systems, signal processing, machine learning, wireless communication, and power-management work into one portable prototype. The battery-powered device records a 30-second electrocardiogram (ECG), estimates heart rate, checks whether the rhythm appears normal or shows signs of atrial fibrillation (AFib), and sends the result to a phone over Bluetooth. It is an educational engineering prototype, not a clinical medical device.

- **Portable sensing** — an Arduino Nano 33 IoT collects the ECG signal and processes it locally, without needing a cloud connection
- **On-device decision** — a compact neural network examines five six-second portions of the recording and combines their votes into one normal-or-AFib result
- **Heart-rate measurement** — a separate signal-processing path finds heartbeats and converts the spacing between them into beats per minute
- **Phone connection** — Bluetooth Low Energy sends the heart rate and rhythm classification to a phone
- **Battery management** — the system runs from a single 9 V battery and powers itself down after the ECG signal has been absent for an extended period
- **Measured results** — the final battery test reached **84.4%** rhythm-classification accuracy on 199 scored records, and results were available about **2.84 seconds** after each 30-second recording ended
- **Live demonstration** — in one finger-electrode test, the prototype reported **89 bpm** and no AFib while an Apple Watch measured **87 bpm**; this single comparison demonstrates the workflow rather than clinical accuracy

**Demo:** [Mobile ECG Device Capstone on YouTube](https://www.youtube.com/watch?v=C4mK1A029fk)

[![Mobile ECG Device Capstone Demo](https://img.youtube.com/vi/C4mK1A029fk/hqdefault.jpg)](https://www.youtube.com/watch?v=C4mK1A029fk)

<details>
<summary><strong>Stills</strong></summary>

![Mobile ECG device system architecture](images/ecg-system-architecture.png)

![ECG neural-network classifier architecture](images/ecg-neural-network-architecture.png)

![Battery-powered mobile ECG hardware setup](images/ecg-hardware-setup.jpg)

![ECG input and acquired-signal loopback validation](images/ecg-loopback-validation.png)

![Battery-powered AFib classification results](images/ecg-battery-classification.png)

![Lab 9 heart-rate validation with 961 valid estimates and 37 invalid outputs](images/ecg-heart-rate-validation.png)

![Final battery power-state measurements](images/ecg-power-states.png)

</details>

---

## Education

- **Dartmouth College** — M.Eng. Computer Engineering, Mar 2025 – Mar 2027  
  Featured: *[How Mikael Asfaw Used Dartmouth’s Online M.Eng. to Bridge Hardware, Software, and AI](https://blog.coursera.org/stories/how-mikael-asfaw-used-dartmouths-online-meng-to-bridge-hardware-software-and-ai/)*
- **University of Southern California** — M.S. Mechanical Engineering, Aug 2012 – May 2013
- **University of Southern California** — B.S. Mechanical Engineering, Aug 2008 – May 2012

---

## Selected Patent Portfolio

19+ pending and granted U.S. and international matters spanning context-aware systems, microphone arrays, spatial audio, beamforming, acoustic sensing, electroacoustic transducers, bone conduction, and embedded signal processing.

### Context-Aware, Edge-AI & Adaptive Audio
- Pending U.S. App. No. 19/560,372 — *Head-Mounted Device with Contextual Awareness*
- U.S. 11,586,407 — Audio data manipulation based on display orientation
- U.S. 11,620,976 — Acoustic echo cancellation based on display orientation
- U.S. 11,340,861 — Audio data manipulation based on microphone orientation

### Microphones, Wind Noise & Acoustic Sensing
- U.S. 12,413,887 — Sintered filter material and grille design to mitigate wind noise
- U.S. 10,887,713 — Microphone defect detection
- U.S. 10,028,045 — Combined microphone and lighting device

### Beamforming, Binaural Audio & Spatial Processing
- U.S. 10,897,672 — Speaker beam steering using microphone-array and depth-camera input
- U.S. 11,044,568 — Head-wearable apparatus for binaural audio generation
- U.S. 10,567,898 — Binaural audio generation in wearable devices
- U.S. 11,361,781 — Dynamic beamforming to improve SNR in head-worn devices

### Speaker Systems & Transducer Architecture
- U.S. 10,687,146 / 10,194,248 — Speaker with flex-circuit acoustic radiator
- U.S. 10,178,469 — Damping spring for transducer systems
- WO 2023/172256 — Speaker with integrated pressure sensor and barometric vent

### Bone Conduction & Wearable Audio
- U.S. 9,998,829 — Bone-conduction transducer with enhanced low-frequency performance
- U.S. 9,936,301 — Composite yoke for a bone-conduction transducer
- U.S. 9,766,481 — Closed-loop audio processing for bone-conduction systems

Full schedule and claim-level summaries available upon request.

---

### Author

Author: [Mikael Asfaw](https://www.linkedin.com/in/mikael-asfaw-72723a2b/)  
License: [Proprietary — see LICENSE.md](LICENSE.md)  
Created: Feb 18, 2025  
Updated: Sep 27, 2026

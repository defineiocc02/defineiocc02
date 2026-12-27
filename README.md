<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/reedlab-dark.svg?v=2">
  <img src="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/reedlab-light.svg?v=2" width="100%" alt="ReedLab — AI-Driven Analog Design">
</picture>

## Hi, I'm Starynight

I design analog and mixed-signal ICs in Wuhan, China. I studied at Huazhong University of Science and Technology (HUST).

**ReedLab** is where I explore **AI-driven analog design**. My main test case is the high-precision successive approximation register (SAR) ADC.

> **If I can afford just one more circuit simulation, which experiment should I run?**

[Research](#research-interests) · [Projects](#projects) · [Lab note](#what-a-spectrum-can-miss) · [Blog](https://github.com/defineiocc02/Blog) · [All repositories](https://github.com/defineiocc02?tab=repositories)

## Research interests

- **AI agents for analog design.** I want an agent to read a schematic, propose a testable explanation for a failure, run a controlled experiment and revise its recommendation when the waveforms disagree.
- **Simulation-efficient optimization.** I study when a behavioral model can rule out a design early, and when a transistor-level simulation is worth the cost. I'm especially interested in the effects of mismatch, settling and process variation.
- **Precision SAR ADCs.** I work on two-stage converters, capacitive DACs, residue amplification and reference settling. A recurring question is how much of an analog error is still observable in the digital output.
- **Calibration and hardware verification.** I follow an algorithm from floating-point estimates to fixed-point arithmetic, RTL and physical implementation. I care about rare failures that can disappear in an average or an FFT.

## Projects

### Converter architectures

| Project | What to explore |
| --- | --- |
| [20-bit SAR digital IP](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification) | Follow a conversion through an 18-slice residue DAC, digital element matching and fixed-point reconstruction. The design targets 40 MS/s. [Design walkthrough](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification/tree/main/docs/guide/deep_dive) · [RTL](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification/blob/main/rtl/top/ad4080_chip_top.sv) |
| [20-bit SAR model · 10 MS/s](https://github.com/defineiocc02/20bit10mSarAdc) | Explore partial interleaving and the time available for residue amplification. Compare the target architecture with the [behavioral results](https://github.com/defineiocc02/20bit10mSarAdc/blob/main/20b10m/model/results/report.md). |
| [20-bit SAR model · 5 MS/s](https://github.com/defineiocc02/20bit5msar) | Trace a single-front-end Simulink model through its [model map](https://github.com/defineiocc02/20bit5msar/blob/main/analysis/model_map/README.md) and [error budget](https://github.com/defineiocc02/20bit5msar/blob/main/design/budget/ERROR_BUDGET_REV03.md). |

### Calibration, algorithms and implementation

| Project | What to explore |
| --- | --- |
| [12-bit SAR calibration](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc) | Separate capacitor mismatch from weight-estimation error using a [known-weight control](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/main/src/python_cal/validation/mismatch_transfer_sweep.py) and a [noise sweep](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/main/src/python_cal/analysis/sweep_noise_vs_pairs.py). |
| [16-bit residue estimation](https://github.com/defineiocc02/SAR_ADC_Verification) | Compare seven estimators in MATLAB and inspect the [numerical tests](https://github.com/defineiocc02/SAR_ADC_Verification/blob/main/tests/run_numeric_tests.m) behind the spectral analysis. |
| [Digital calibration RTL](https://github.com/defineiocc02/Digital_process.srcs) | Read the [calibration controller](https://github.com/defineiocc02/Digital_process.srcs/blob/main/rtl/sar_calib_ctrl_serial.sv), residue estimator and [Q8 reconstruction logic](https://github.com/defineiocc02/Digital_process.srcs/blob/main/rtl/sar_reconstruction.sv) for a split-sampling SAR ADC. |
| [SAR16 back-end review](https://github.com/defineiocc02/SAR16_Digital_Backend_Signoff) | Trace hold, DRC and LVS findings back to the implementation reports. The [independent review](https://github.com/defineiocc02/SAR16_Digital_Backend_Signoff/blob/main/report/SAR16_独立核查报告_20260919.md) records the open signoff issues. |

I also work on **chopper and auto-zero circuits** for a 12-bit SAR ADC and **FPGA-based calibration** on the ACX720-V3. Those design files are private.

## What a spectrum can miss

In a [12-bit SAR stress test](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/main/docs/VALIDATION_STATUS.md), all 100 simulated mismatch samples passed the dynamic checks. Two exceeded the 1 LSB limit on peak integral nonlinearity (INL).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/linearity-dark.svg">
  <img src="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/linearity-light.svg" width="100%" alt="Peak INL versus calibrated SNDR for 100 simulated ADCs. Seeds 10062 and 10080 exceeded 1 LSB, reaching 1.02918 and 1.00010 LSB.">
</picture>

Each point represents one Monte Carlo seed with 1% unit-capacitor mismatch. I added 0.3 mV RMS comparator noise during calibration and switched it off for normal conversion.

For an AI sizing agent, those two outliers change the next experiment. I'd replay the failing seeds with the true capacitor weights, then compare the transfer curves to see whether the estimator or the decision tree needs attention.

[Per-seed data](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/36980b385320d25a0e7141c6a9f47341c09253ea/evidence/mismatch_matrix/mismatch_1p0_calnoise_0p3mV/final_pipeline_235ed7c8.csv) · [Run conditions](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/36980b385320d25a0e7141c6a9f47341c09253ea/evidence/mismatch_matrix/mismatch_1p0_calnoise_0p3mV/final_summary_235ed7c8.json) · [Calibration model](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/tree/main/src/python_cal)

## Tools and reading

I use **Python, MATLAB and Simulink** for modeling, **SPICE and Verilog-A** for circuit experiments, and **SystemVerilog** for digital implementation. I also study language models and RISC-V computer architecture.

I keep the following forks as references.

- **Analog EDA** · [Virtuoso Bridge Lite](https://github.com/defineiocc02/virtuoso-bridge-lite) · [ADCToolbox](https://github.com/defineiocc02/ADCToolbox)
- **Machine learning** · [Hands-On Large Language Models](https://github.com/defineiocc02/Hands-On-Large-Language-Models) · [Dive into Deep Learning](https://github.com/defineiocc02/d2l-zh) · [Deep Learning Foundations and Concepts](https://github.com/defineiocc02/Deep_Learning_Foundation_and_Concepts-Springer)
- **Architecture and formal methods** · [Processor architecture IP projects](https://github.com/defineiocc02/goossens-book-ip-projects) · [Lean 4 proof collection](https://github.com/defineiocc02/pequalnp-proofs)

[Technical notes](https://github.com/defineiocc02/Blog/tree/main/docs) · [Reproduction guide](https://github.com/defineiocc02/defineiocc02/blob/main/REPOSITORY_GUIDE.md) · [GitHub](https://github.com/defineiocc02)

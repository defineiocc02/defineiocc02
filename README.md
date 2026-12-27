<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/reedlab-dark.svg?v=2">
  <img src="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/reedlab-light.svg?v=2" width="100%" alt="ReedLab，AI-Driven Analog Design，AI 驱动的模拟电路设计">
</picture>

我是 **Starynight**，研究 **AI 驱动的模拟电路设计**。我用高精度 SAR ADC 做实验，探索 AI 怎样结合电路约束和已有波形，选出最值得做的下一次仿真。

[项目](https://github.com/defineiocc02?tab=repositories)　·　[技术笔记](https://github.com/defineiocc02/Blog/tree/main/docs)　·　[复现指南](https://github.com/defineiocc02/defineiocc02/blob/main/REPOSITORY_GUIDE.md)

### 如果只能再跑一次仿真

给 ADC 输入一条上升斜坡，输出码却偶尔往回跳。该增加校准次数，还是改电容阵列？

我会先在模型里用[阵列的真实权重](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/main/src/python_cal/validation/mismatch_transfer_sweep.py)解码，并关掉比较器噪声。若仍然退码，就去查冗余判决和码值映射。若退码消失，再[扫描噪声与平均次数](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/main/src/python_cal/analysis/sweep_noise_vs_pairs.py)。我希望 AI 在提出改动之前，也能说清什么结果会推翻它的判断。

### 精选项目

**[12 位 SAR ADC 校准](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc)**  
从电容失配到数字权重，比较 Python 模型与 RTL 的校准结果。[验证记录](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc/blob/main/docs/VALIDATION_STATUS.md)

**[20 位两级 SAR ADC](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification)**  
跟踪同一笔转换，查看残差 DAC 的片选记录如何参与定点重构。[原理图解](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification/tree/main/docs/guide/deep_dive) · [转换核 RTL](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification/blob/main/rtl/sar_core/adc_digital_ip_v21.sv)

**[16 位数字后端复核](https://github.com/defineiocc02/SAR16_Digital_Backend_Signoff)**  
从时序和版图报告回查设计假设，记录仍未闭合的签核问题。[独立核查报告](https://github.com/defineiocc02/SAR16_Digital_Backend_Signoff/blob/main/report/SAR16_独立核查报告_20260919.md)

<details>
<summary>更多实验与工具</summary>

- **建模与验证**　[校准收敛模型](https://github.com/defineiocc02/Digital_process.srcs/tree/main/analysis/surrogate) · [七种残差算法](https://github.com/defineiocc02/SAR_ADC_Verification) · [数字校准 RTL](https://github.com/defineiocc02/Digital_process.srcs)
- **架构探索**　[5 MS/s 单前端](https://github.com/defineiocc02/20bit5msar) · [10 MS/s 部分交织](https://github.com/defineiocc02/20bit10mSarAdc)
- **开源工具的 Fork**　[Virtuoso 与 AI Agent](https://github.com/defineiocc02/virtuoso-bridge-lite) · [ADCToolbox](https://github.com/defineiocc02/ADCToolbox)
- **阅读资料的 Fork**　[动手学深度学习](https://github.com/defineiocc02/d2l-zh) · [深度学习基础](https://github.com/defineiocc02/Deep_Learning_Foundation_and_Concepts-Springer) · [大语言模型实践](https://github.com/defineiocc02/Hands-On-Large-Language-Models) · [处理器设计](https://github.com/defineiocc02/goossens-book-ip-projects)

</details>

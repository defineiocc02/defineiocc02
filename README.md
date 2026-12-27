<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/reedlab-dark.svg">
  <img src="https://raw.githubusercontent.com/defineiocc02/defineiocc02/main/assets/reedlab-light.svg" width="100%" alt="ReedLab，圆日中的河流逐渐变成量化台阶">
</picture>

我是 **Starynight**，做高精度 SAR ADC 的行为建模、数字校准和硬件验证。调试时，我常把同一组输入送进 Python 模型和 RTL，逐拍对照，找出第一个对不上的码。

[技术笔记](https://github.com/defineiocc02/Blog/tree/main/docs)　·　[复现指南](https://github.com/defineiocc02/defineiocc02/blob/main/REPOSITORY_GUIDE.md)　·　[全部仓库](https://github.com/defineiocc02?tab=repositories)

## 从一次转换看懂两级 SAR

**粗码相同，为什么还要记住选中了哪些电容？**

在我的 [20 位两级 SAR ADC 项目](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification)中，残差 DAC 从 18 个单元中轮换选出 8 个。电容有失配，同样的粗码换一组单元，实际扣掉的电荷就可能不同。数字核因此要记录这一次的片选和开关状态，查出对应的校准权重，再结合第二级的 13 位细码，重构出 20 位输出。

[电容轮换图解](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification/blob/main/docs/guide/deep_dive/01_rdac_and_interleaving.md)　→　[校准与重构](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification/blob/main/docs/guide/deep_dive/06_events_calib_recon.md)　→　[`recon_v21.sv`](https://github.com/defineiocc02/20bit_SAR_ADC_Behaviour_Verification/blob/main/rtl/sar_core/recon_v21.sv)

## 其他项目

| 项目 | 可以在这里看到 |
| --- | --- |
| [12 位 SAR 电容失配校准](https://github.com/defineiocc02/Behavioral-modeling-of-12bit-calibrated-sar-adc) | 从单位电容失配出发，对照 Python 模型和可综合 RTL 的校准结果。 |
| [16 位 SAR 残差估计](https://github.com/defineiocc02/SAR_ADC_Verification) | 在相同噪声和失配条件下，用 MATLAB 比较七种残差估计算法。 |
| [校准控制与定点重构](https://github.com/defineiocc02/Digital_process.srcs) | 在 SystemVerilog 中用校准权重和残差估计值，把原始判决重构为 16 位输出。 |
| [16 位 SAR 数字后端复核](https://github.com/defineiocc02/SAR16_Digital_Backend_Signoff) | 对照布线后时序、DRC 和 LVS 报告，追踪尚未解决的签核问题。 |

<details>
<summary>更多行为模型、开源工具与学习资料</summary>

- **两级 SAR 行为模型**　[5 MS/s 单前端](https://github.com/defineiocc02/20bit5msar) · [10 MS/s 部分交织](https://github.com/defineiocc02/20bit10mSarAdc)
- **常用工具的 Fork**　[ADCToolbox](https://github.com/defineiocc02/ADCToolbox) · [virtuoso-bridge-lite](https://github.com/defineiocc02/virtuoso-bridge-lite)
- **学习资料的 Fork**　[数据转换器设计](https://github.com/defineiocc02/goossens-book-ip-projects) · [动手学深度学习](https://github.com/defineiocc02/d2l-zh) · [深度学习基础](https://github.com/defineiocc02/Deep_Learning_Foundation_and_Concepts-Springer) · [大语言模型实践](https://github.com/defineiocc02/Hands-On-Large-Language-Models)

</details>

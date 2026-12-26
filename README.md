<img src="https://raw.githubusercontent.com/zmdlmd/zmdlmd/main/assets/landscape.png" width="100%" alt="A footbridge across an ink landscape becomes an audio waveform, then a set of contour lines.">

## zmdlmd　·　Applied AI

I build tools that let people check a model’s answer against the original photo, a speaker’s words, a cited page or a measured baseline.

我做多模态模型和智能体应用，希望每个回答都能回到照片、录音、原文或实验记录中去核对。

### Selected projects　·　项目精选

**[PalmGuide](https://github.com/zmdlmd/PalmGuide)** · [掌纹与典籍](https://github.com/zmdlmd/PalmGuide/blob/main/README.zh-CN.md) · [CPU demo ↗](https://github.com/zmdlmd/PalmGuide#quick-start)<br>
Why can Qwen3-VL trace three palm lines while the image measurements support only two?

**[NewsFactcheck Agent](https://github.com/zmdlmd/NewsFactcheck-Agent)** · [新闻核查](https://github.com/zmdlmd/NewsFactcheck-Agent/blob/main/README.zh-CN.md) · [Example ↗](https://github.com/zmdlmd/NewsFactcheck-Agent#which-source-gets-the-last-page-fetch)<br>
Follow a claim through a LangGraph search for evidence on both sides and inspect the sources it ranked first.

**[WhisperX LLM Minutes](https://github.com/zmdlmd/whisperx-llm-minutes)** · [访谈纪要](https://github.com/zmdlmd/whisperx-llm-minutes/blob/main/README.zh-CN.md) · [CSV ↗](https://github.com/zmdlmd/whisperx-llm-minutes/blob/main/docs/example-review.csv)<br>
Correct a speaker label in a transcript and rebuild the Q&A without processing the audio again.

**[StreamDFP Extension](https://github.com/zmdlmd/StreamDFP-LLM-Extension)** · [硬盘故障预测](https://github.com/zmdlmd/StreamDFP-LLM-Extension/blob/master/README.zh-CN.md) · [Results ↗](https://github.com/zmdlmd/StreamDFP-LLM-Extension#findings-by-drive-model)<br>
Compare failure recall across 12 drive models and see when adding LLM features hurt performance.

### PalmGuide in three stages　·　从微调到应用

[**Report training**](https://github.com/zmdlmd/qwen3-vl-palmistry-lora) → [**Demo · 06:18**](https://zmdlmd.github.io/palmguide-ierg5050/#demo) → [**Ablation study**](https://github.com/zmdlmd/PalmGuide/blob/main/docs/experiments.md)

早期我用 LoRA 和 GRPO 训练模型撰写报告。后来我把问题拆开，让视觉模型辨认纹路，用图像算法测量可见片段，再把传统说法对应到书页。

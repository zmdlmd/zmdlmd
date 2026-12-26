<img src="https://raw.githubusercontent.com/zmdlmd/zmdlmd/main/assets/landscape.png" width="100%" alt="A footbridge across an ink landscape becomes an audio waveform, then a set of contour lines.">

## zmdlmd　·　Applied AI

I build tools that let people check a model’s answer against the original photo, a speaker’s words, a cited page or a measured baseline.

我关注多模态模型和智能体，想让读者在拿到答案后，能从照片、录音、原文或实验记录里找到核对的依据。

### Selected projects　·　项目精选

| Project | What you can check | Start here |
|:---|:---|:---|
| **[PalmGuide](https://github.com/zmdlmd/PalmGuide)**<br>视觉观察与典籍检索 | Why does an observer find three palm lines but report measurements for only two? | [CPU demo](https://github.com/zmdlmd/PalmGuide#quick-start) · [中文](https://github.com/zmdlmd/PalmGuide/blob/main/README.zh-CN.md) |
| **[NewsFactcheck Agent](https://github.com/zmdlmd/NewsFactcheck-Agent)**<br>新闻核查 | What evidence supports a claim, and what did the agent find when it searched for contradictions? | [Example](https://github.com/zmdlmd/NewsFactcheck-Agent#which-source-gets-the-last-page-fetch) · [中文](https://github.com/zmdlmd/NewsFactcheck-Agent/blob/main/README.zh-CN.md) |
| **[WhisperX LLM Minutes](https://github.com/zmdlmd/whisperx-llm-minutes)**<br>中文访谈纪要 | Can you correct a speaker label and rebuild the Q&A without transcribing the recording again? | [Sample CSV](https://github.com/zmdlmd/whisperx-llm-minutes/blob/main/docs/example-review.csv) · [中文](https://github.com/zmdlmd/whisperx-llm-minutes/blob/main/README.zh-CN.md) |
| **[StreamDFP Extension](https://github.com/zmdlmd/StreamDFP-LLM-Extension)**<br>磁盘故障预测 | On which drive models does adding LLM features improve recall, and when should you keep the baseline? | [Results](https://github.com/zmdlmd/StreamDFP-LLM-Extension#findings-by-drive-model) · [中文](https://github.com/zmdlmd/StreamDFP-LLM-Extension/blob/master/README.zh-CN.md) |

### One question across three builds　·　掌纹项目的三个版本

[**Report training**](https://github.com/zmdlmd/qwen3-vl-palmistry-lora)　→　[**Recorded demo · 06:18**](https://zmdlmd.github.io/palmguide-ierg5050/#demo)　→　[**Vision ablation**](https://github.com/zmdlmd/PalmGuide/blob/main/docs/experiments.md)

最初我用 LoRA 和 GRPO 训练模型写报告。后来我把问题拆开，让视觉模型辨认纹路，用图像算法测量可见片段，再把传统说法对应到书页。上面的三个入口分别保留了训练实验、课程演示和最新的对照结果。

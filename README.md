<h1 align="center">StreamScribe: Streaming Audio-Visual Dense Video Captioning for Long Videos</h1>

<p align="center">
  <a href="https://openreview.net/profile?id=~Yuancheng_Wei1">Yuancheng Wei</a><sup>1</sup>,
  <a href="https://openreview.net/profile?id=~Linli_Yao2">Linli Yao</a><sup>1</sup>,
  <a href="https://openreview.net/profile?id=~Lei_Li14">Lei Li</a><sup>2</sup>,
  <a href="https://openreview.net/profile?id=~Guanyu_Chen28">Guanyu Chen</a><sup>1</sup>,
  <a href="https://openreview.net/profile?id=~Haojie_Zhang2">Haojie Zhang</a><sup>3</sup>,
  <a href="https://openreview.net/profile?id=~Hao_Zhou8">Hao Zhou</a><sup>4</sup>,
  <a href="https://openreview.net/profile?id=~Fandong_Meng3">Fandong Meng</a><sup>4</sup>,
  <a href="https://openreview.net/profile?id=~Xu_Sun1">Xu Sun</a><sup>1,*</sup>
</p>
<p align="center">
  <sup>1</sup>Peking University &nbsp; <sup>2</sup>The University of Hong Kong<br>
  <sup>3</sup>South China University of Technology &nbsp; <sup>4</sup>Tencent<br>
  <sup>*</sup>Corresponding author
</p>

## 📖 Overview

**StreamScribe** watches and listens to a long video as it plays. When it detects the end of an event, it writes a timestamped caption and keeps watching. **LongAVCap-Bench** measures how much of the video those captions cover and how well they read together over time.

![An hour-long video illustrates full-context captioning, sparse frame sampling, and StreamScribe’s streaming captions.](assets/teaser.png)

## 📋 TODO

- [ ] Release the benchmark (LongAVCap-Bench)
- [ ] Release StreamScribe-9B
- [ ] Release the training data

## 🏆 LongAVCap-Bench

LongAVCap-Bench contains **260 videos** totaling **154.7 hours**. A video lasts **35.7 minutes** on average and contains **143.1 semantic segments**. For each segment, at least two annotators check which details a caption should cover across six dimensions: background, event, action, entity, speech, and sound.

![Benchmark construction from long videos through segmentation, captioning, checklist extraction, human verification, and evaluation.](assets/benchmark.png)

We report two complementary scores, each averaged across three independent judges:

- **SODA<sub>m</sub>** aligns predicted captions with reference segments in time and scores how well each caption covers the corresponding checklist.
- **Fluency** measures how naturally the captions read in sequence. Judges score both the full narrative and shorter blocks on a 1–5 scale.

## 🧠 StreamScribe-9B

Built on MiniCPM-O-4.5, StreamScribe reads incoming frames and synchronized audio. It emits `<|watch|>` while an event unfolds and `<|speak|>` when it is ready to caption the completed segment. By default, the model retains one preceding segment alongside the current one.

![Streaming inference and the corresponding training design for the segment-aware sliding window.](assets/framework.png)

During **streaming inference**, the window advances by whole segments. Position Rebasing lets the model reuse the retained KV cache. During **stream-consistent training**, the Segment Causal Mask and System-Prompt Replication give each segment access to the same context it will see at inference.

## 📊 Main Results

### LongAVCap-Bench

StreamScribe-9B scores **47.13** on overall SODA<sub>m</sub>, compared with **39.47** for TimeChat-Captioner and **33.03** for fixed-window Gemini 3.6 Flash. It leads in five of the six content categories. TimeChat-Captioner scores highest on speech, and full-context Gemini scores highest on Fluency.

![Table 2. LongAVCap-Bench results for all 15 configurations, including input modality, frame rate, Fluency, six content categories, and overall SODAₘ.](assets/results/longavcap.png)

### Caption-based VideoQA

How much information can a reader recover from the captions alone? Across four benchmarks, three QA models achieve **61.26%** average accuracy using StreamScribe captions, compared with **58.58%** using Gemini 3.6 Flash captions and **57.05%** using TimeChat-Captioner captions.

![Table 3. Caption-only QA accuracy on DailyOmni, WorldSense, VideoMME, and LVOmniBench, with results for each QA model.](assets/results/videoqa.png)

### Short audio-visual captioning

StreamScribe scores **52.04** on LongVALE, ahead of Gemini 3.6 Flash (**47.49**). On OmniDCBench, StreamScribe scores **31.39** and Gemini leads with **35.26**.

<a href="assets/results/short-dvc.png"><img src="assets/results/short-dvc.png" width="540" alt="Table 4. SODAₘ on OmniDCBench and LongVALE for five captioning models."></a>

### Generalization across backbones

The same framework raises SODA<sub>m</sub> from **4.37 to 41.30** on Qwen2.5-Omni-3B and from **10.85 to 45.89** on the 7B model. Fluency also improves on all three backbones.

<a href="assets/results/backbones.png"><img src="assets/results/backbones.png" width="540" alt="Table 6. Fixed-window baseline and streaming results for MiniCPM-O-4.5 and both Qwen2.5-Omni backbones."></a>

### Inference efficiency

With the same MiniCPM-O-4.5 backbone and training data, StreamScribe cuts the average wait for a caption from **57.76 s to 17.42 s** compared with offline training and fixed-window inference. Fluency rises from 3.61 to 3.82, while SODA<sub>m</sub> falls from 50.73 to 47.13.

<a href="assets/results/efficiency.png"><img src="assets/results/efficiency.png" width="540" alt="Table S4. Captioning quality, real-time factor, mean caption waiting time, and peak allocated memory."></a>

<details>
<summary><strong>Component and context ablations</strong> (Tables 5, S1, and S2)</summary>

**Streaming components.** With standard supervised fine-tuning, adding Position Rebasing to the segment-aware sliding window raises SODA<sub>m</sub> from 32.06 to 42.11. Adding the Segment Causal Mask and System-Prompt Replication during training brings it to 47.13.

<a href="assets/results/components.png"><img src="assets/results/components.png" width="540" alt="Table 5. Contributions of individual inference and training components on LongAVCap-Bench."></a>

**History for fixed-window baselines.** On the 32-video subset, Gemini 3.6 Flash achieves its highest SODA<sub>m</sub> with two preceding one-minute windows. The MiniCPM-O-4.5 and Qwen2.5-Omni baselines score highest with only the current window.

![Table S1. Fixed-window baseline scores with zero to three preceding windows.](assets/results/fixed-window-history.png)

**History for streaming inference.** Retaining one preceding semantic segment gives the highest Fluency (3.78). Retaining two gives the highest SODA<sub>m</sub> (43.25).

<a href="assets/results/retained-segments.png"><img src="assets/results/retained-segments.png" width="540" alt="Table S2. Streaming caption quality with zero to three preceding semantic segments under standard supervised fine-tuning."></a>

</details>

<details>
<summary><strong>Results by evaluation judge</strong> (Table S3)</summary>

All three judges rank StreamScribe first on overall SODA<sub>m</sub>. Across the 15 configurations, their mean pairwise Spearman rank correlation is 0.99 for SODA<sub>m</sub> and 0.96 for Fluency.

![Table S3. Fluency and SODAₘ scores from DeepSeek, Qwen, and GLM for each model and inference setting.](assets/results/per-judge.png)

</details>

## 🔍 Streaming Example

In a tutorial about connecting Printful to an online store, StreamScribe detects four webpage transitions at **29:27, 29:36, 29:41, and 29:47**. Its captions distinguish the page loading, app selection, connection confirmation, and return to the store dashboard. MiniCPM-O-4.5 summarizes the sequence in a single caption spanning 29:23–29:59.

![Timeline comparing four webpage transitions detected by StreamScribe with one longer caption from MiniCPM-O-4.5.](assets/boundaries.png)

## Code

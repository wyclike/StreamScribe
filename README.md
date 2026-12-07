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

Selected audio-visual results on **LongAVCap-Bench** from the paper’s main comparison. Higher is better for both metrics.

| Model | Inference setting | Overall SODA<sub>m</sub> ↑ | Fluency ↑ |
| --- | --- | ---: | ---: |
| Gemini 3.6 Flash | Full context, 1 FPS | 13.51 | **4.57** |
| Gemini 3.6 Flash | Fixed window | 33.03 | 4.35 |
| MiniCPM-O-4.5 (9B) | Fixed window | 20.55 | 2.36 |
| TimeChat-Captioner (7B) | Fixed window | 39.47 | 3.54 |
| **StreamScribe-9B** | **Streaming** | **47.13** | 3.82 |

In a separate comparison using the **same backbone and training data**, switching from offline training and fixed-window inference to StreamScribe reduced the average wait for a caption from **57.76 s to 17.42 s**. Fluency rose from 3.61 to 3.82, while SODA<sub>m</sub> fell from 50.73 to 47.13.

## 🔍 Streaming Example

In a tutorial about connecting Printful to an online store, StreamScribe detects four webpage transitions at **29:27, 29:36, 29:41, and 29:47**. Its captions distinguish the page loading, app selection, connection confirmation, and return to the store dashboard. MiniCPM-O-4.5 summarizes the sequence in a single caption spanning 29:23–29:59.

![Timeline comparing four webpage transitions detected by StreamScribe with one longer caption from MiniCPM-O-4.5.](assets/boundaries.png)

## Code

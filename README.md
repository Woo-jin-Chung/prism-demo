<div align="center">

# PRISM

### Cross-Region Cross-Band Coupling for Interpretable Speech Decoding from sEEG

<a href="https://woo-jin-chung.github.io/prism-demo/"><img src="https://img.shields.io/badge/▶_Demo_Page-Open-1f6feb?style=for-the-badge" alt="Open the demo page"></a>

**🔗 https://woo-jin-chung.github.io/prism-demo/**

</div>

> [!IMPORTANT]
> The paper is currently under review. The paper link and citation will be provided upon acceptance.

Supplementary mel-spectrogram comparisons for **PRISM: Cross-Region Cross-Band Coupling for Interpretable Speech Decoding from sEEG**.

## 🎧 What's on the demo page

- **Abstract** and **architecture** of PRISM
- **Mel-spectrogram comparison** tables, one per participant group
  - Neurons & Behavior — participants 1, 2, 3
  - Single Word Production Dutch
  - SpeechTargets

Each column is a single held-out utterance decoded by every method from the same sEEG recording; each row is a method:

> Ground Truth · **PRISM (proposed)** · EDR · NeuroIncept · Swin3D · BrainTalker

## 🖼️ How the cells were made

Ground truth and every prediction are rendered by the same script, with the same colour map and the same axis limits, from the mel spectrograms the models actually output — 40 bins, 16 kHz audio, hop 256.

Some baselines emit fewer mel frames than the target and were trained against the target's opening frames only, so they reconstruct a prefix of the utterance rather than all of it. Every cell of a column is therefore cropped to the same window, the widest prefix all methods cover. No row is ever stretched to fill the axis, which would misalign its frames against the others.

## 📁 Repository Structure

| Path | Contents |
|---|---|
| `index.html` | The demo page: abstract, architecture, and the comparison tables |
| `assets/architecture.png` | Model overview |
| `assets/<corpus>/<method>/sample<N>.png` | One mel-spectrogram cell |
| `index.json` | Which recording and utterance each cell came from |

The extraction, rendering, and page-building scripts live with the paper's source; this repository holds only the finished page.

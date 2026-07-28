# PRISM — Speech Decoding from sEEG

Supplementary mel-spectrogram comparisons for
**PRISM: Cross-Region Cross-Band Coupling for Interpretable Speech Decoding from sEEG**.

**Demo page:** open `index.html`, or browse the hosted version once GitHub Pages is enabled.

## What is here

| Path | Contents |
|---|---|
| `index.html` | the page: abstract, architecture, and the comparison tables |
| `assets/architecture.png` | model overview |
| `assets/<corpus>/<method>/sample<N>.png` | one mel-spectrogram cell |
| `index.json` | which recording and utterance each cell came from |

Five tables, one per participant group: three from Neurons & Behavior, one from Single Word
Production Dutch, one from SpeechTargets. Each column is a single held-out utterance decoded by
every method from the same sEEG recording; each row is a method, in the order

> Ground Truth · **PRISM (proposed)** · EDR · NeuroIncept · Swin3D · BrainTalker

## How the cells were made

Ground truth and every prediction are rendered by the same script, with the same colour map and
the same axis limits, from the mel spectrograms the models actually output — 40 bins, 16 kHz audio,
hop 256.

Some baselines emit fewer mel frames than the target and were trained against the target's opening
frames only, so they reconstruct a prefix of the utterance rather than all of it. Every cell of a
column is therefore cropped to the same window, the widest prefix all methods cover. No row is ever
stretched to fill the axis, which would misalign its frames against the others.

## Reproducing

Predictions are dumped per participant and per model, then rendered and assembled. The extraction,
rendering, and page-building scripts live with the paper's source; this repository holds only the
finished page.

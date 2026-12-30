# TimeSift: Selecting Video Instruction Data for Event-Order Understanding

**Eren Zeytun, Toprak Gündoğdu** · Robert College

Data4VFM Workshop @ WACV 2027

📄 [Paper (PDF)](TimeSift_Data4VFM_camera_ready.pdf)

## TL;DR

Select video training data by whether the answer needs **time**, not whether it needs **video**.

Selecting video instruction data by how much the video helps favors examples that a single frame already answers. TimeSift instead scores each example by how much more likely its reference answer is under chronologically ordered frames than under shuffled frames, calibrated against permutation noise.

- **+6.1 to +9.5 points** on TempCompass event order over the GDO-VDS selector, across Qwen3-VL-4B, Qwen3-VL-8B and Gemma 3 4B
- At Qwen3-VL-4B, **14% of a 30k pool** beats training on the full pool on Vinoground text (+5.0) and TempCompass yes/no (+2.0)

## Contacts
-eren.zeytun383@gmail.com

-guntop.29@robcol.k12.tr

## Code

Code coming soon.

## Citation

```bibtex
@inproceedings{zeytun2027timesift,
  title     = {TimeSift: Selecting Video Instruction Data for Event-Order Understanding},
  author    = {Zeytun, Eren and G{\"u}ndo{\u{g}}du, Toprak},
  booktitle = {Data4VFM Workshop at WACV},
  year      = {2027}
}
```

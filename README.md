# Meditation and the brain

The page is driven by an open EEG table, not by a drawn activation map.

Braboszcz, Cahn, Levi, Fernandez, and Delorme compared three meditation traditions with a control group. The analyzed subset is 16 people in each group. The released 60–110 Hz medians are in `data/median_gamma_power.csv`. The 7–11 Hz medians are in `data/median_alpha_power.csv`. Lifetime hours and the combined gamma values are in `data/gamma_experience.csv`.

- Paper: https://doi.org/10.1371/journal.pone.0170647
- Number tables, CC BY 4.0: https://doi.org/10.5281/zenodo.57911
- Recordings, CC0, OpenNeuro ds003969: https://openneuro.org/datasets/ds003969

The recordings release has 98 people. The spectral table is the matched subset of 16 per group. Choosing a tradition or a block (meditation, instructed thinking, breath focus) changes the color of the 3D brain. Drag the brain to turn it.

EEG is the summed electrical rhythm at the scalp. The authors reported that muscle and eye components did not explain the group difference. The individual values overlap.

```powershell
python -m http.server 8765
```

From the research folder, open http://127.0.0.1:8765/meditation-brain/

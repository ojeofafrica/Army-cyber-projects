# Corrections — Army Cyber Projects Portfolio

**Date:** 2 December 2026
**Repository:** `ojeofafrica/Army-cyber-projects` (public, main branch)
**Files corrected:** `Army_cyber_projects.ipynb`, `README.md`; new file `requirements.txt`
**Status:** Prepared locally for Ephraim's approval. Nothing has been pushed to GitHub, no sign-in, no one contacted.

## How it was checked

Both files were downloaded from the repository (raw.githubusercontent.com) and every reported issue was verified against the actual files before any change was made. The corrected notebook was re-executed end to end in a fresh venv (pandas 3.1.2, NumPy 2.5.5, matplotlib 3.11.2) and runs with zero errors; its saved outputs match the claims in the corrected README.

## Issues verified and corrections made

1. **DDoS data mismatch (README vs notebook) — confirmed and fixed.** README listed DDoS as `[10, 15, 14, 20, 18, 25]`; the notebook (the executed source of truth) has `[10, 15, 14, 20, 25, 23]`. README corrected to the notebook's values, and the dashboard code block now shows the full notebook code.
2. **Phishing section understated — confirmed and fixed.** README showed only 5 keywords and a simple `any()` boolean. The notebook has 11 keywords and a scoring system (+1 per keyword, +2 for a link, Phishing if score >= 3). README now shows the notebook's actual code and explains the scoring.
3. **Dashboard code block incomplete — confirmed and fixed.** README only defined the data dictionary. The block now matches the notebook: DataFrame, stacked bar chart titled "Cyber Threat Trends (2025)", axis labels, legend, `tight_layout()`, `plt.show()`.
4. **Missing space bug — confirmed in the notebook only.** The notebook printed `Detected6 anomalies`. Fixed to `Detected {…} anomalies` in the notebook code. The README's code block already had the space, so no change was needed there.
5. **No random seed — confirmed and fixed.** Added `np.random.seed(42)` before the data generation in the notebook (and in the README code block). **New anomaly count with seed 42: 1 anomaly** out of 100 simulated values (the old saved output of 6 was from an unseeded run and was not reproducible). The README states this count.
6. **Broken Markdown fence in "How to Run" step 2 — confirmed and fixed.** The opening ``` fence before `pip install pandas numpy matplotlib` was missing; restored. Also added `pip install -r requirements.txt` as an alternative.
7. **Placeholder clone URL — confirmed and fixed.** Was `https://github.com/<yourusername>/Army_cyber_projects.git` with `cd Army_cyber_projects`. Now the real URL `https://github.com/ojeofafrica/Army-cyber-projects.git` and `cd Army-cyber-projects`.
8. **Non-existent sample_outputs/ folder — confirmed and fixed.** The Repository Structure listed `sample_outputs/` but the repo holds no chart or image files (the only chart is embedded in the notebook). Entry removed; the structure now lists the notebook, README.md and requirements.txt.
9. **requirements.txt — added.** Lists `pandas`, `numpy`, `matplotlib`, matching what the README tells the reader to install.
10. **Contact details — confirmed and fixed.** LinkedIn URL stripped of its `lipi=...` tracking parameter back to the clean profile URL `https://www.linkedin.com/in/ephraim-ojinkeya-136a7a287/`. GitHub entry changed from bare `github.com/ojeofafrica` to a proper `https://github.com/ojeofafrica` link.
11. **Word-boundary matching — applied and verified safe.** The phishing check now uses `re.search(r'\b' + re.escape(keyword) + r'\b', ...)` so "suspend" no longer matches "suspended". Verified by running both versions: all three example emails keep the same classifications (Phishing, Legitimate, Phishing). Email 1's score changes from 5 to 4, which does not change its classification.
12. **Notebook filename — unchanged.** `Army_cyber_projects.ipynb` kept as is, per instruction.

## Verification result

- Notebook re-executed end to end: 3 code cells, execution counts 1–3, **zero errors**.
- Anomaly detector output: `Detected 1 anomalies` (seed 42).
- Dashboard chart regenerated and embedded in the notebook.
- Phishing output: Phishing, Legitimate, Phishing (unchanged).
- README code blocks match the notebook code exactly; all Markdown fences balance (8 blocks).
- All data remains mock/simulated; nothing claims real data, production use, or skills not shown.

## Open questions

- **Licence:** no LICENSE file was added, as the task left this open. If Ephraim wants one (e.g. MIT), say so and it can be added before pushing.
- **Pushing:** nothing has been pushed. Pushing needs Ephraim's approval and a GitHub sign-in (no saved GitHub login is held here).

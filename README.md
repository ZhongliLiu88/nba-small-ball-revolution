# Was 2015 Really a Structural Break in the NBA Small-Ball Revolution?

**Zhongli Liu and Hanbo Xie**

**Research blog:** https://zhongliliu88.github.io/nba-small-ball-revolution/

This repository hosts a statistical research blog and the two notebooks behind it. We ask whether the 2015–16 season marks a structural break in the NBA's move toward small ball, or whether the change was more gradual. The article covers the research problem, the methods (including how we used AI tools), the results, the discussion, the limitations, and the references.

## Research tracks

| Track | Lead | Question | Notebook |
|---|---|---|---|
| A: Draft characteristics and valuation | Zhongli Liu | Did the age, height, weight, BMI, and origin of drafted players, and how these related to draft position, change at 2015? | [`tracka_final.ipynb`](tracka_final.ipynb) |
| B: Shot selection and player adaptation | Hanbo Xie | How did three-point shooting by centers and power forwards change, and how much came from the same players changing their shot selection? | [`trackb_final.ipynb`](trackb_final.ipynb) |

The notebooks are supplementary to the article. Both open on GitHub with their code and saved outputs. If GitHub does not render one, you can view it through nbviewer:

- Track A: https://nbviewer.org/github/ZhongliLiu88/nba-small-ball-revolution/blob/main/tracka_final.ipynb
- Track B: https://nbviewer.org/github/ZhongliLiu88/nba-small-ball-revolution/blob/main/trackb_final.ipynb

## Data sources

The raw data files are **not** included in this repository, because we have not established the right to redistribute them. See [`data/README.md`](data/README.md) for details.

- `all_seasons.csv`: J. Cirtautas, *NBA players*, Kaggle: https://www.kaggle.com/datasets/justinas/nba-players-data
- `Draft Pick History.csv`, *Player Totals*, *Player Shooting*, and *Player Play By Play*: S. Datta, *bball-reference-datasets*, compiled from Basketball-Reference.com, pinned at commit `3981e43c07e963db539c527beb8a7b4b99ec8716`: https://github.com/sumitrodatta/bball-reference-datasets/tree/3981e43c07e963db539c527beb8a7b4b99ec8716/Data

## Reproducing the analysis

### Track A

1. Download `all_seasons.csv` from Kaggle and `Draft Pick History.csv` from the pinned commit above.
2. Place both files in the `data/` folder of this repository.
3. From the repository root, run:

```bash
pip install -r requirements.txt
python -m nbconvert --to notebook --execute tracka_final.ipynb --inplace
```

The notebook uses paths relative to the repository root. It writes its result tables and figures to `tracka_outputs_final/`, which is not tracked in this repository. A full run takes about fifteen seconds. Random procedures use a fixed seed (2025).

`requirements.txt` lists the versions used for the final verified run: Python 3.15.0 on Windows 11 with NumPy 2.5.4, pandas 3.0.6, SciPy 1.18.1, statsmodels 0.15.0, patsy 1.0.3, and Matplotlib 3.11.2.

Notes on the published copy:

- In the saved output of the first code cell, the local folder path has been replaced with `<repository root>`. Nothing else in the notebook has been changed.
- The dataset-audit table lists every CSV file present in `data/`. The saved output was produced with additional files in that folder. With only the two required files, the table has two rows, and all other results are unaffected.

### Track B

The notebook reads its three input tables directly from the pinned commit above, so no local data are needed. It can be run in Google Colab or in a local Jupyter environment with pandas, NumPy, Matplotlib, and statsmodels. The bootstrap uses a fixed seed (2026).

The package versions used for the original Track B analysis in Colab were not recorded. As a separate check, in December 2026 a copy of the notebook was re-executed on a local Windows computer, not in Colab, with Python 3.15.0 and the package versions in `requirements.txt`. Every saved text output was reproduced exactly.

## Limitations

- Both tracks are observational and describe associations, not causes.
- The draft sample is incomplete, mostly in the second round. Player characteristics are measured in a player's first NBA season. Measured heights changed definition in 2019, and our calibration is an average adjustment.
- The Track A break tests use sixteen annual observations, so a modest break could go undetected.
- Track B relies on Basketball-Reference position labels and on eligibility thresholds. The within-player share depends heavily on a few players. The fixed-effects estimate depends on how age and time trends are modeled.

The article discusses these limitations in full.

## AI use

We used AI tools for programming, debugging, review, and research communication. The article's Section 6 and its "AI tools" references describe how they were used.

## Photographs and third-party material

The article includes three photographs from Wikimedia Commons:

- *Stephen Curry* (2017), Keith Allison, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), resized: https://commons.wikimedia.org/wiki/File:Stephen_Curry_(33140701266).jpg
- *Barack Obama with the 2015 NBA champions Golden State Warriors* (2016), The White House, public domain: https://commons.wikimedia.org/wiki/File:Brack_Obama_with_the_2015_NBA_Champions_Golden_State_Warriors.jpg
- *Brook Lopez* (2009), Keith Allison, [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/), resized: https://commons.wikimedia.org/wiki/File:BR00K_L0PEZ.jpg

The photographs remain under their original licenses. The data sets remain subject to their providers' terms. This repository grants no license to third-party data or photographs.

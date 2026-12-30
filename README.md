# BE603 Group 55 | Crowdfunding

Do crowdfunding campaigns with a video raise more money? Does that gap shrink as the written pitch gets longer?

[View the notebook and results](BE603%20Group%2055.ipynb)

## Findings

Across 5,000 US campaigns, the fitted funding gap at the average pitch length of 596 words was **11.85%** in favor of campaigns with video. The evidence was inconclusive on whether that gap shrinks as pitches get longer (interaction p = 0.301).

These are associations. The model uses conventional OLS standard errors, and uneven residual variance limits the precision of the tests.

## Run locally

The notebook includes saved results. To rerun it, use Python 3.12 and the two Group 55 files from Canvas. Keep the CSVs in a local `data` folder next to the notebook.

```text
BE603 Group 55.ipynb
data/
    BE603_campaigns_55.csv
    BE603_contrib_55.csv
```

The campaign file powers the main analysis. The contribution file is used only in the appendix.

```bash
git clone https://github.com/PatrikTang/be603-group-55-crowdfunding.git
cd be603-group-55-crowdfunding
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

On Windows, use `py -3.12 -m venv .venv` and activate with `.venv\Scripts\Activate.ps1` in PowerShell. Once the files are in place, open the notebook and choose **Restart Kernel and Run All Cells**.

## Collaborate

Anyone can read or fork this repository. For push access, ask [@PatrikTang](https://github.com/PatrikTang) directly and include your GitHub username.

1. Pull the latest `main` and create a branch for your change.
2. Coordinate before editing the same notebook cells to avoid merge conflicts.
3. Run all cells and check the diff for raw data or student details.
4. Push your branch and open a pull request for review.

Keep student numbers, raw datasets and course handouts out of public commits.

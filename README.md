# Do full moons really bring chaos?

[Read the report](reports/full-moon-study.pdf) · [View the slides](reports/presentation.pdf) · [Watch the presentation](https://youtu.be/sVXe1nW7jI0)

New Yorkers filed **16.5% more noise complaints** on nights when the full moon occurred between 8 p.m. and 4 a.m. Across the five boroughs, that worked out to 282.6 complaints per borough on those nights and 242.5 on other nights.

Only 25 dates met that definition. Could the moon help predict a busy night once we knew the borough, day of the week, weather and previous night's complaint count?

## What the models found

We trained four models on 2020–2023 data, compared settings on 2024 data and tested on 2025. Random Forest had the lowest average error. Adding lunar information did little to change its predictions.

| Random Forest inputs | Average absolute error per borough-night |
| --- | ---: |
| Calendar, borough, weather and prior complaints | 55.62 complaints |
| Same inputs plus lunar information | 56.16 complaints |

The estimated improvement was −0.54 complaints, with a 95% interval from −1.31 to +0.12. That range includes zero. The higher raw average alone cannot tell us whether the moon caused more complaints. We also used observed overnight weather, so these results describe a retrospective comparison.

## Explore the study

- [Noise models](analysis/noise-models.ipynb) compares Decision Tree, Random Forest, Gradient Boosting and Histogram Gradient Boosting. Section 7 examines the Random Forest results.
- [Reported crime](analysis/crime-comparison.ipynb) compares assault, harassment and robbery reports, then checks the differences against nearby dates on the same weekday.
- [Dataset](data/Full_Moon_NYC_Borough_Nights_2020_2025.csv) contains 10,955 rows, one for each borough on each of 2,191 nights from January 1, 2020 through December 30, 2025. The date marks the start of the night.
- [Data collection](docs/data-collection.md), [cleaning assumptions](docs/cleaning.md) and [sources](docs/sources.txt) explain how we combined city records, weather and lunar data.

## Run the analysis

From the repository root, use Python 3.11 or 3.12 in a virtual environment and run

```sh
python -m pip install -r requirements.txt
python -m jupyter lab analysis
```

Open either notebook and run its cells in order. Both use the included CSV. The noise notebook fits the models and saves charts and prediction tables. The optional animation is off by default.

The [collection scripts](collection/) are only needed to rebuild the dataset. From a separate working directory, run `build_moon_data.py` and `yearly_moon_weather.py` before `combine_moon.py`. The scripts write to the current directory. Live public records can change. The [311 notebooks](collection/311/) cover separate data checks.

## Original submission

[FullMoonFinalFolder.zip](FullMoonFinalFolder.zip) preserves the submitted files, including the full notebook with its experimental appendix, editable report and AI usage documentation. The [initial proposal](docs/proposal.pdf) describes an earlier classification idea. The final analysis predicts complaint counts.

Max Begun, Akshay Chebiyam and Samy Kuang · GSB 5544 · December 2026

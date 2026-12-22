# Digital Marketing Analytics

A beginner-friendly Python project that analyses sample digital marketing campaign data.

## Features
- Reads campaign data from a CSV file using Pandas.
- Calculates click-through rate (CTR), conversion rate, cost per click (CPC), and cost per conversion.
- Prints a campaign summary in the terminal.
- Exports a detailed CSV report and two charts.

## Project structure
```text
Digital-Marketing-Analytics/
├── data/
│   └── marketing_data.csv
├── src/
│   └── analysis.py
├── output/                 # Generated reports and charts appear here
├── requirements.txt
└── README.md
```

## Requirements
- Python 3.9 or newer
- pip

## Run the project

Open a terminal in this project folder and run:

```bash
python -m pip install -r requirements.txt
python src/analysis.py
```

If your computer uses the `py` launcher on Windows, you can run:

```bash
py -m pip install -r requirements.txt
py src/analysis.py
```

## Dataset
The included CSV contains illustrative sample campaign data. It is not live data from any company or advertising platform.

Columns:
- `campaign`: campaign name
- `channel`: marketing channel
- `impressions`: number of times an ad/content was shown
- `clicks`: number of clicks
- `conversions`: desired actions recorded
- `spend`: sample campaign spend

## Metrics
- **CTR** = clicks / impressions × 100
- **Conversion rate** = conversions / clicks × 100
- **CPC** = spend / clicks
- **Cost per conversion** = spend / conversions

## Next improvements
- Add your own campaign dataset.
- Compare performance by channel.
- Build an interactive dashboard.

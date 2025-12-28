# Data Visualisation in Python

A single Jupyter notebook (`Data_Visualisation_in_Python.ipynb`) that demonstrates common plotting techniques with Matplotlib (and a few Seaborn examples). It walks through line plots, bar charts, pie charts, stack plots, histograms, scatter plots, violin plots, time series, box plots, and heatmaps.

## Prerequisites
- Python 3.8+
- Jupyter Notebook (or VS Code with the Python extension)
- Libraries: matplotlib, seaborn, pandas, numpy

Install the dependencies:
```bash
pip install matplotlib seaborn pandas numpy
```

## How to use
1. Open `Data_Visualisation_in_Python.ipynb` in Jupyter or VS Code.
2. Run cells top-to-bottom to see examples of each plot type.
3. Adjust the sample data lists/arrays to experiment with your own numbers.

## What the notebook covers
- Matplotlib basics: importing, pyplot workflow, styling, legends, grids, `tight_layout`, saving figures.
- Line plots: single/multi-series, markers, linestyles, colors, widths, grids, stackplot fill.
- Bar charts: single/multiple bars, grouped bars with tick adjustments, line+bar combos, width tweaks.
- Pie charts: labels, explode slices, start angle, colors, shadows, autopct percentages, legends.
- Scatter plots: marker shapes, size scaling, colormaps, multiple groups, colorbar usage.
- Distributions: histograms with bins/edges, box plots (options, outliers, horizontal), violin plots.
- Time series: `plot_date`, rotated ticks, markers, grid control.
- Heatmaps: random matrices via `imshow`, seaborn `heatmap` with the flights pivot.

## Who this is for
- Target level: beginner-to-junior data analyst learning Python plotting fundamentals.
- Outcomes: after running the notebook, you should comfortably customize axes/legends/styles, pick a chart type for basic comparisons, proportions, distributions, and time series, and export figures for reports.

## Saving figures
Several cells show `plt.savefig("plot1.png")`. Update the filename to save your own outputs.

## Notes
- All examples use small in-memory data for clarity; replace with your datasets as needed.
- If a plot does not render in VS Code, ensure the Python extension is installed and an interpreter is selected.

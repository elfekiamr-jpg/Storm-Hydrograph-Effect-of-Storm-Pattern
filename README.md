# Storm Pattern & Hydrograph Shape

Interactive demo showing how a storm's rainfall timing — front-loaded, center-loaded, back-loaded, or uniform — reshapes the runoff hydrograph, even when the total rainfall depth stays the same.

**[View the live demo](https://elfekiamr-jpg.github.io/Storm-Hydrograph-Effect-of-Storm-Pattern/storm_hydrograph_explainer.html)**

## What it does

- Pick a storm pattern and watch the hyetograph (rainfall) and hydrograph (discharge) redraw
- Adjust storm duration and total rainfall depth with sliders
- Toggle "Compare all four" to overlay every pattern on one hydrograph and see how peak timing and magnitude shift
- Hit "Animate" to replay the storm and runoff response from scratch

## How it works

The model is a discrete convolution of effective rainfall against a triangular unit hydrograph:

- Unit hydrograph: time to peak `Tp = 4 h`, base time `Tb = 11 h`
- Runoff coefficient: `C = 0.55` (constant loss ratio)
- Four rainfall distributions (uniform, front-loaded, center-loaded, back-loaded) redistribute the same total depth across the same duration

This is a **synthetic teaching model** — illustrative only, not calibrated to a specific basin.

## Files

- `storm_hydrograph_explainer.html` — the interactive page (pure HTML/CSS/JS, no build step, no dependencies)

## Run locally

Just open `storm_hydrograph_explainer.html` in a browser, or serve it with any static file server.

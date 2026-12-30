# Milk indicator dashboard

A web prototype for exploring colour and optional ATP inputs. The landing page shows an animated simulation. The analysis page uses fixed rules. No trained classifier or laboratory validation is implied.

## Explore the calculation

1. Serve the project with `python -m http.server 8000 --bind 127.0.0.1` and open [the dashboard](http://127.0.0.1:8000).
2. Open [the analysis page](analyze.html). With only RGB data, the colour score carries the full weight.
3. With both inputs, the score is 0.55 × RGB score + 0.45 × ATP score. Normalized inputs of 0.20 and 0.80 give 0.47.
4. Compare this value with the individual scores. Their disagreement can be hidden by the weighted average.

Use synthetic data only. The score is not a probability. The categories cannot establish contamination, freshness or safety for consumption.

# GO/Epoxy UAV Composite Digital Twin

Browser-based digital twin of graphene-oxide/epoxy glass-fibre laminates for UAV structures, calibrated to the PhD thesis
"Study of a graphene-based polymer matrix composite for drone" (S. Maharana, BPUT, 2026).

Open `index.html` in any modern browser (or publish with GitHub Pages). No installation needed.

## Modules
1. Material designer: GO 0–6 vol.%, woven/chopped mat, 6–12 layers → UTS, E, elongation, flexural strength with scatter.
2. Virtual test lab: ASTM D3039 tensile and ASTM D790 flexural tests with replicate specimens.
3. Ageing & Bayesian: UV/RH/temperature ageing, S(t)=S0·exp(−λt), Bayesian posterior, MCMC trace, reliability. Real measured data can be pasted in.
4. UAV structure: 1200 g / 700 mm span demonstrator; flight, bending and drop tests; Tsai–Wu failure; 10,000-sample Monte Carlo.
5. AI lab: ANN surrogate trained in the browser, parity plot, permutation feature importance.
6. Data campaign: full-factorial virtual experiments with seeded, reproducible CSV export.
7. Model card: calibration data, independent checks, editable assumptions, validity domain, and methods text for papers.

## Data provenance
Every output is **simulated**. Each CSV starts with header lines recording the twin version, seed, calibration source and all model assumptions.
Report twin-generated results as simulated data in publications, and keep them separate from measured data.

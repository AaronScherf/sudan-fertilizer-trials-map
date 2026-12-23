# Information-optimized fertilizer trials in Sudan: interactive map

An interactive map that accompanies the research proposal *Information-Optimized Fertilizer Trials in Sudan: Modeling Returns from a Proposed Plot-Level Response Study to Support Efficient Fertilizer Allocation*.

**Open the map:** https://aaronscherf.github.io/sudan-fertilizer-trials-map/

The page is a single self-contained HTML file (`index.html`) that works offline. It has four tabs:

- **Story**: ten guided steps through the proposal's argument and results. Link to a step with `#step=N`.
- **Explore**: every layer, with choices of crop, prior, trial design and budget level. Click a zone for its numbers.
- **Table**: results by zone-crop combination, budget levels and the funding order.
- **About**: definitions, sources and limits.

## What the numbers are

Every value is model output computed from public data. None is an observation of crop response in Sudan, and the money values are orders of magnitude, not forecasts. The values come from a simulation of how a capped fertilizer programme would split its nitrogen across 11 zone-crop combinations before and after the proposed trials. No field data have been collected.

## Sources and licences

- Trial archive: Optimizing Fertilizer Recommendations in Africa (OFRA) response-function dataset (Wortmann et al.; Dryad, doi:10.5061/dryad.tt6h5h1, CC0). It is shown here only as medians by trial site.
- Country borders: Natural Earth (public domain).
- Sudanese state boundaries: HarvestStat Africa v1.2 (Lee et al.; CC BY 4.0).
- Irrigation: FAO Global Map of Irrigation Areas, version 5 (Siebert et al. 2013).
- Climate: ERA5-Land (Copernicus Climate Change Service).
- Soils: iSDAsoil (Hengl et al. 2021; CC BY 4.0).
- Elevation: SRTM (NASA, public domain).
- Prices: World Bank Commodity Price Data (Pink Sheet).

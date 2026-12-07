# Amendment: National-scale processing for Fiji

This version keeps the **same Random Forest methodology** as the enhanced workflow, but changes how large raster data are handled so the notebook is more suitable for a national AOI such as Fiji.

## Why the amendment was needed

The Fiji test contained approximately **32,516 × 23,749 spatial pixels (about 772 million pixels)** and **32 Sentinel-2 time steps**. With multiple spectral bands and indices, forcing the full temporal median or prediction stack into memory can cause Dask workers to be killed.

## What has changed

1. **Spatial chunks reduced from 2048 × 2048 to 512 × 512.**
   - Each worker receives a smaller spatial job.
   - This reduces peak memory pressure.

2. **The national temporal median is now lazy.**
   - Old approach: `scaled.median("time").compute()`
   - Amended approach: `scaled.median(dim="time", skipna=True)`
   - The full Fiji median is no longer loaded into memory at once.

3. **Training-point extraction still uses `.compute()`.**
   - This is intentional because only the satellite pixels underneath the labelled points are calculated.

4. **National prediction no longer uses `.values` on the entire raster.**
   - The previous small-AOI approach could materialise all predictors in RAM.
   - Prediction is now applied block-by-block with xarray/Dask.

5. **The statistical model has not been changed.**
   - The 80/20 stratified evaluation remains.
   - The enhanced predictors remain.
   - The final production Random Forest is still trained using all verified labelled samples after evaluation.

## Important distinction

These amendments are **computational changes**, not changes to the scientific classification method. A prediction for Fiji still uses the same trained Random Forest and predictor definitions; the raster is simply processed in manageable blocks.
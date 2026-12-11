## Overview
In this project, I examined the relationship between current speed and water temperature at Arroyo Quemada Reef, a kelp forest site located in Santa Barbara, CA.

## Hypothesis
I hypothesized that the two variables would exhibit statistically significant coherence with an inverse relationship (approximately opposite in phase) at periods of 2-8 days, with slower currents associated with higher temperatures.

<b>Rationale for hypothesis:</b>
Slower currents may lead water to linger around the reef longer and accumulate more heat. I chose a period of 2 to 8 days to capture fluctuations timescales longer than the dominant tidal cycles. This choice was supported by [Rosman et al.'s (2007)](https://doi.org/10.1029/2005JC003430) study on a Santa Cruz kelp forest, where they identified subtidal current variability between 0.13 and 0.51 cycles per day (approximately 2 to 8 days).

## Data
The dataset comes from Santa Barbara Coastal LTER's Arroyo Quemada Reef mooring, which can be found [here](https://doi.org/10.6073/pasta/3f14e31ea8538378554cd9c9ec42a783).

## Methodology
First, I matched measurements by depth, aligned sampling intervals for both variables using a period with high data coverage, and filled missing observations using linear interpolation. I then selected 32-day segments to capture four complete cycles at the longest hypothesized period of 8 days. Afterwards, I demeaned and detrended each segment, applied a Hann window to segments with 50% overlap, and computed spectra.

I calculated coherence and phase to quantify the frequency-dependent relationships between current speed and water temperature. To identify statistically significant coherence peaks, I applied an α=0.05 significance threshold and adjusted for multiple testing within the hypothesized frequency band. I also calculated 95% confidence intervals to quantify uncertainty in the phase estimates. 

### Supplementary Analyses

To explore potential physical mechanisms, I computed coherence and phase between each velocity component and temperature. I also conducted a sensitivity analysis with 64-day segment lengths to assess the robustness of results and to determine whether the two coherence peaks represented distinct signals.

## Findings
Current speed and temperature exhibited statistically significant coherence within the hypothesized frequency band when using 32-day segments. Temperature lagged current speed by approximately a quarter of a cycle (1.01-1.67 days), with 95% confidence intervals excluding the hypothesized ±180°. These findings provide partial support for my hypothesis and suggest that more complex physical mechanisms may be involved.

<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/speed_temp_coh_phase_full.svg" width="700">
<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/speed_temp_coh_phase_peaks.svg" width="700">

### Supplementary Findings
Northward velocity generally exhibited higher coherence with temperature than eastward velocity. Given the approximately east-west orientation of Arroyo Quemada Reef's coastline, this suggests that cross-shore water transport may be especially important for influencing temperature variability.

<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/vel_temp_coh_phase_full.svg" width="700">

Current speed and water temperature no longer exhibited a statistically significant coherence when using 64-day segments. This was due to a higher significance threshold, although the peaks are largely similar to the 32-day segment version, highlighting the trade-off between frequency resolution and statistical uncertainty in spectral estimation.

<img src="https://raw.githubusercontent.com/tiffanydwinell/arroyo-quemada-time-series/main/figures/speed_temp_sensitivity.svg" width="700">

## Limitations
1. The analysis is of a single kelp forest location and may not generalize to other sites.
2. Other environmental drivers, such as wind, solar radiation, and upwelling, were not explicitly accounted for.
3. The statistical significance of coherence depended upon segment length, limiting confidence in our coherence peak results.
4. Importantly, we cannot make any causal claims from this analysis.

## Reproducing the Analysis
1. Install the required Python libraries. See ```requirements.txt``` for details.
2. Open and run the Jupyter notebook sequentially to reproduce the analysis and visualizations.

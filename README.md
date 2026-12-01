# Risk assessment of a catastrophe bond

This notebook is my study guide created in the attempt to understand and apply Extreme Value Theorem. In there, I produce an assessment of a fictitious catastrophe bond by building a hazard model of hurricane landfalls with surface sea temperature as a covariate. 
 
## What it does
 
1. **Data.** Loads hurricane landfalls from HURDAT2 (1900–2025) and the August–October mean surface sea temperature (SST) in the Main Development Region from NOAA ERSST.
2. **Frequency.** Fits a Bayesian negative binomial model of annual landfalls, with SST as a covariate.
3. **Intensity.** Using Bayesian modeling, estimates parameters of the Generalized Pareto Distribution to fit it to wind speeds above 64 knots.
4. **Hazard curve.** Combines frequency and intensity to get the annual exceedance probability and return period of hurricanes with a particular wind speed.
5. **Loss.** Uses Monte Carlo algorithm to estimate annual losses for a fictitious catastrophe bond covering Florida.
6. **Bond pricing.** Calculates expected loss, the fair spread, mean return, VaR and expected shortfall of a catastrophe bond under different climate scenarios. 

## Key results
* If the sea surface temperature rises by 0.5 degree Celsius (1 standard deviation), expected landfalls rise by about 39%.
* I found that SST has only a weak effect on storm intensity, however, that is heavily debatable.
* Under 0.7 degree Celsius warming, the bond's expected loss rises from about 1.5% to 4.4%.
* If the spread stays at today's price, the investor's mean return falls below the 4% risk-free rate.


## Data
Find the necessary datasets here:
* `HURDAT2_AL_1851_2025.csv`: [NOAA National Hurricane Center](https://www.nhc.noaa.gov/data/#hurdat)
* `sst.mnmean.nc`: [NOAA ERSST v5](https://psl.noaa.gov/data/gridded/data.noaa.ersst.v5.html)

 
## Limitations
* The percentage of landfalls that hit Florida is assumed to be constant, and Florida storms are assumed to share the basin-wide intensity distribution.
* The damage function and footprint calculation are just modeling assumptions.
 

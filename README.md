# Balcony solar with 4 modules instead of 2: yield, self-consumption and battery in 20 European cities (2026)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24629481.svg)](https://doi.org/10.5281/zenodo.24629481)

What does a plug-in ("balcony") solar system earn with **four modules (2,000 Wp) instead of two (900 Wp)** on
an 800 W inverter? Hour-by-hour simulation for **20 cities** in Germany, Austria and France, **4 mountings**, with and
without a battery. Same calculation as the free [EarlyDex balcony solar check](https://earlydex.com/de/) (map, address
and building shade), here without buildings.

Study pages: [Deutsch](https://earlydex.com/de/balkonkraftwerk-4-module-studie/) · [Français](https://earlydex.com/fr/kit-solaire-4-panneaux-etude/). Published 2026-11-28 by [EarlyDex](https://earlydex.com/).

## Key results (Germany and Austria, median of 13 cities)

| Mounting | 2 modules, €/year (self-used) | 4 modules, €/year (self-used) | gain from 2 extra modules | lost above 800 W | battery adds, 2 / 4 modules |
|---|---|---|---|---|---|
| South, 30° tilt | 184 (60 %) | 228 (42 %) | +44 € (+24 %) | 19 % | +71 / +112 € |
| South, vertical (balcony) | 152 (69 %) | 196 (46 %) | +44 € (+29 %) | 12 % | +44 / +105 € |
| West, vertical (balcony) | 113 (75 %) | 164 (53 %) | +51 € (+45 %) | 9 % | +24 / +78 € |
| East/West, 15° (flat roof) | 179 (70 %) | 230 (46 %) | +51 € (+29 %) | 10 % | +47 / +97 € |

- Doubling the modules (+122 % peak power) raises savings by only **+22 to +46 %**.
- With 4 south-facing modules at 30°, **18-23 %** of the output is above 800 W and lost.
- The 2 extra modules (about 180 €) still pay back in **3.3-4.5 years**.
- **A battery pays off much better with 4 modules**: +78 to +112 €/year vs +24 to +71 €/year with 2.

## File

`data/balcony_solar_4_vs_2_modules.csv`: one row per city and mounting (80 rows). Columns:

| column | meaning |
|---|---|
| city, country, lat, lon | location |
| mounting | `sued30` south 30°, `sued90` south vertical, `west90` west vertical, `ostwest15` east/west 15° (half the modules each side) |
| price_eur_kwh | household electricity price (Eurostat 2026-S1; Germany without the standing charge) |
| household_load_w | constant household load used for self-consumption (calibrated per city, see method) |
| kwh_900wp | yearly AC output, 2 modules |
| self_use_900wp, self_use_900wp_battery | share of the output used in the home, without / with battery |
| eur_900wp, eur_900wp_battery | yearly savings, without / with battery |
| kwh_2000wp_before_800w_cap, kwh_2000wp, kwh_lost_above_800w | 4 modules: output before and after the 800 W limit |
| self_use_2000wp, self_use_2000wp_battery, eur_2000wp, eur_2000wp_battery | as above, 4 modules |
| eur_more_with_2_extra_modules | savings of 4 modules minus 2 modules, without battery |
| payback_years_2_extra_modules_180eur | 180 € / eur_more_with_2_extra_modules |
| payback_years_battery_500eur_900wp, payback_years_battery_500eur_2000wp | 500 € / yearly gain of the battery |

## Method

- **Yield**: PVGIS 5.3 (European Commission JRC), PVcalc 2005-2023 monthly means, 14 % system losses, terrain horizon
  only (no buildings or trees). 2 modules = 900 Wp, 4 modules = 4 × 500 Wp.
- **800 W limit**: each month loses the share of output above 800 W, computed hour by hour on PVGIS seriescalc 2021-2023.
- **Self-consumption**: a constant household load per city, set so that 2 modules facing south at 30° use 60 % of
  their output in the home (90 % with a battery), typical values from balcony solar studies. The same household is
  used for every mounting and for 2 or 4 modules (212-277 W depending on the city).
- **Battery**: 1.7 kWh usable, 85 % round-trip efficiency, 2.5 W standby. Example prices: 400 € (2-module kit),
  580 € (4-module kit), 500 € (battery). Exported electricity is not paid.
- **Limits**: real households do not consume evenly; building and tree shade is not included. The online tool
  computes both for a given address.

## License and citation

CC BY 4.0. Please cite:

> EarlyDex (2026), *Balcony solar with 4 modules instead of 2: yield, self-consumption and battery in 20 European cities (2026)*, https://doi.org/10.5281/zenodo.24629481. https://earlydex.com/de/balkonkraftwerk-4-module-studie/

Sources: PVGIS © European Union (JRC); Eurostat (nrg_pc_204). EarlyDex is not affiliated with the European Commission.

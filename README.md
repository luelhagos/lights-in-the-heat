# Lights in the Heat

A scrollytelling data story about how household electricity use rises with cooling demand, and how that rise differs for detached houses, attached houses, apartments and mobile homes.

**Live story:** https://luelhagos.github.io/lights-in-the-heat/

## Data and method
- 2020 Residential Energy Consumption Survey (RECS), U.S. Energy Information Administration, public-use file v7: 18,496 households weighted to about 123.5 million U.S. homes.
- Survey-weighted linear regression of log annual electricity use on cooling degree days × housing type, adjusting for floor area, household size, income, year built and heating fuel. Standard errors use the 60 jackknife replicate weights.
- Results are associations from 2020, not cause and effect.

## Files
- `index.html`: the whole story in one self-contained file (no external libraries or requests).

## Sources
- U.S. Energy Information Administration. *2020 Residential Energy Consumption Survey (RECS) public-use microdata file*, Version 7. https://www.eia.gov/consumption/residential/data/2020/index.php?view=microdata
- U.S. Energy Information Administration. *Using the microdata file to compute estimates and relative standard errors (RSEs)* (survey and replicate weights). https://www.eia.gov/consumption/residential/data/2020/pdf/microdata-guide.pdf
- U.S. Energy Information Administration. *2020 RECS consumption and expenditures technical documentation* (estimated electricity for households without billing records). https://www.eia.gov/consumption/residential/data/2020/pdf/2020%20RECS%20CE%20Methodology_Final.pdf
- U.S. Energy Information Administration. *Electricity use in homes* (air conditioning share of residential electricity). https://www.eia.gov/energyexplained/use-of-energy/electricity-use-in-homes.php
- U.S. Energy Information Administration. *Degree-days* (definition of cooling degree days). https://www.eia.gov/energyexplained/units-and-calculators/degree-days.php
- Drehobl, A., Ross, L., & Ayala, R. (2020). *How high are household energy burdens?* American Council for an Energy-Efficient Economy. https://www.aceee.org/research-report/u2006

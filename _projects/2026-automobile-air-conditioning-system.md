---
layout: project
title: Automobile Air-Conditioning System
description: Convert an automobile air-conditioning system from R-134a to R-1234yf
technologies:
  - Thermodynamics
featured: true
image: /assets/images/2110%20Portfolio-1.jpg
imagealt: Table with the states and calculations for R-1234yf

---
![Table with the states and calculations for R-1234yf]({{ "/assets/images/2110%20Portfolio-1.jpg" | relative_url }})

![Comparisons for using R-134a and R-1234yf]({{ "/assets/images/2110%20Portfolio-2.jpg" | relative_url }})

## Notes on Calculations

- P1 and P2 are from the saturation pressures at 5 and 50 C from the R-1234yf temperature table.
- State 2s is in the saturation dome because s1=1.5987 is less than sg=1.6092kJ/(kg*K) at 50 C
- T2 was interpolated from the 13 bar row.
- The discharge enthalpies may use two different reference points, so no % change.

## Discussion

The objective of this project was to compare the effects of changing an automotive air-conditioning system from R-134a to R-1234yf. The purpose was to determine what would change when you change the refrigerant, even though the required cooling service remains the same. The changes noted were that the mass flow rate increased, meaning you would need to pump more refrigerant to get the same cooling. The volumetric flow rate at the compressor inlet increased by 14.6%, meaning that at the same speed, the compressor would have to be that much bigger. It would need more mass flow because qe dropped by 25.2%. The compressor power increased by 10.5% and the cooling COP is down by 9.5% so it costs more energy for the same cooling. The condenser heat increased by 2.3% so the condenser works slightly harder. The pressures changed by only a little bit so the system runs on similar pressures as before. The expansion valve would also need to let more refrigerant through at a similar pressure change. To get the same 6.5kW of cooling with the new refrigerant R-1234yf, the new system would need a larger compressor and an adjusted expansion valve, and it would be less efficient.
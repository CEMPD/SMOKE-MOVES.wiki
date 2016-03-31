The table below lists which MOVES pollutants are included in the generated runspec files depending on the `POLLUTANTS` option specified. The `POLLUTANTS` option is part of the county-specific control.in file ([example file](https://raw.githubusercontent.com/CEMPD/SMOKE-MOVES/master/inputs/06001/control.in)) and can have any combination of the options:

`OZONE, PM, TOXICS, GHG, METALS`

To generate MOVES output consistent with the pollutant mapping files `pollutant_mapping_AQ_CB05.csv` or `pollutant_mapping_AQ_CB6.csv`, set the `POLLUTANTS` option to `OZONE, PM, GHG`. For the pollutant mapping files `pollutant_mapping_AQ_NATA.csv` or `pollutant_mapping_NEI.csv`, use all of the pollutant options `OZONE, PM, TOXICS, GHG, METALS`.

Entries labeled as "prereq" indicate that the MOVES pollutant is included in the runspec because it is a pre-requisite for one or more of the desired pollutants.

MOVES Pollutant ID | MOVES Pollutant Name | OZONE | PM | TOXICS | GHG | METALS
--- | --- | --- | --- | --- | --- | ---
1 | Total Gaseous Hydrocarbons | X | prereq | prereq | prereq | prereq
2 | Carbon Monoxide (CO) | X |  |  |  | 
3 | Oxides of Nitrogen (NOx) | X |  |  |  | 
5 | Methane (CH4) | prereq |  |  | X | 
6 | Nitrous Oxide (N2O) |  |  |  | X | 
20 | Benzene | X |  |  |  | 
21 | Ethanol | X |  |  |  | 
22 | MTBE | X |  |  |  | 
23 | Naphthalene particle | X |  |  |  | 
24 | 1,3-Butadiene | X |  |  |  | 
25 | Formaldehyde | X |  |  |  | 
26 | Acetaldehyde | X |  |  |  | 
27 | Acrolein | X |  |  |  | 
30 | Ammonia (NH3) |  | X |  |  | 
31 | Sulfur Dioxide (SO2) |  | X |  |  | 
32 | Nitrogen Oxide (NO) | X |  |  |  | 
33 | Nitrogen Dioxide (NO2) | X |  |  |  | 
34 | Nitrous Acid (HONO) | X |  |  |  | 
35 | Nitrate (NO3) |  | X |  |  | 
36 | Ammonium (NH4) |  | X |  |  | 
40 | 2,2,4-Trimethylpentane | X |  |  |  | 
41 | Ethyl Benzene | X |  |  |  | 
42 | Hexane | X |  |  |  | 
43 | Propionaldehyde | X |  |  |  | 
44 | Styrene | X |  |  |  | 
45 | Toluene | X |  |  |  | 
46 | Xylene | X |  |  |  | 
51 | Chloride |  | X |  |  | 
52 | Sodium |  | X |  |  | 
53 | Potassium |  | X |  |  | 
54 | Magnesium |  | X |  |  | 
55 | Calcium |  | X |  |  | 
56 | Titanium |  | X |  |  | 
57 | Silicon |  | X |  |  | 
58 | Aluminum |  | X |  |  | 
59 | Iron |  | X |  |  | 
60 | Mercury Elemental Gaseous |  |  |  |  | X
61 | Mercury Divalent Gaseous |  |  |  |  | X
62 | Mercury Particulate |  |  |  |  | X
63 | Arsenic Compounds |  |  |  |  | X
65 | Chromium 6+ |  |  |  |  | X
66 | Manganese Compounds |  | X |  |  | 
67 | Nickel Compounds |  |  |  |  | X
68 | Dibenzo(a,h)anthracene particle |  |  | X |  | 
69 | Fluoranthene particle |  |  | X |  | 
70 | Acenaphthene particle |  |  | X |  | 
71 | Acenaphthylene particle |  |  | X |  | 
72 | Anthracene particle |  |  | X |  | 
73 | Benz(a)anthracene particle |  |  | X |  | 
74 | Benzo(a)pyrene particle |  |  | X |  | 
75 | Benzo(b)fluoranthene particle |  |  | X |  | 
76 | Benzo(g,h,i)perylene particle |  |  | X |  | 
77 | Benzo(k)fluoranthene particle |  |  | X |  | 
78 | Chrysene particle |  |  | X |  | 
79 | Non-Methane Hydrocarbons | prereq |  | prereq |  | 
80 | Non-Methane Organic Gases | prereq |  |  |  | 
81 | Fluorene particle |  |  | X |  | 
82 | Indeno(1,2,3,c,d)pyrene particle |  |  | X |  | 
83 | Phenanthrene particle |  |  | X |  | 
84 | Pyrene particle |  |  | X |  | 
86 | Total Organic Gases | X |  |  |  | 
87 | Volatile Organic Compounds | X |  | prereq |  | 
90 | Atmospheric CO2 |  |  |  | X | 
91 | Total Energy Consumption |  | prereq |  | prereq | 
92 | Petroleum Energy Consumption |  |  |  |  | 
93 | Fossil Fuel Energy Consumption |  |  |  |  | 
98 | CO2 Equivalent |  |  |  |  | 
100 | Primary Exhaust PM10 – Total |  | X |  |  | 
106 | Primary PM10 - Brakewear Particulate |  | X |  |  | 
107 | Primary PM10 - Tirewear Particulate |  | X |  |  | 
110 | Primary Exhaust PM2.5 - Total |  | X |  |  | 
111 | Organic Carbon |  | X | prereq |  | 
112 | Elemental Carbon |  | X |  |  | 
115 | Sulfate Particulate |  | X | prereq |  | 
116 | Primary PM2.5 - Brakewear Particulate |  | X |  |  | 
117 | Primary PM2.5 - Tirewear Particulate |  | X |  |  | 
118 | Composite - NonECPM |  | prereq | prereq |  | 
119 | H2O (aerosol) |  | X | prereq |  | 
121 | CMAQ5.0 Unspeciated (PMOTHR) |  | X |  |  | 
122 | Non-carbon Organic Matter (NCOM) |  | X |  |  | 
130 | 1,2,3,7,8,9-Hexachlorodibenzo-p-Dioxin |  |  | X |  | 
131 | Octachlorodibenzo-p-dioxin |  |  | X |  | 
132 | 1,2,3,4,6,7,8-Heptachlorodibenzo-p-Dioxin |  |  | X |  | 
133 | Octachlorodibenzofuran |  |  | X |  | 
134 | 1,2,3,4,7,8-Hexachlorodibenzo-p-Dioxin |  |  | X |  | 
135 | 1,2,3,7,8-Pentachlorodibenzo-p-Dioxin |  |  | X |  | 
136 | 2,3,7,8-Tetrachlorodibenzofuran |  |  | X |  | 
137 | 1,2,3,4,7,8,9-Heptachlorodibenzofuran |  |  | X |  | 
138 | 2,3,4,7,8-Pentachlorodibenzofuran |  |  | X |  | 
139 | 1,2,3,7,8-Pentachlorodibenzofuran |  |  | X |  | 
140 | 1,2,3,6,7,8-Hexachlorodibenzofuran |  |  | X |  | 
141 | 1,2,3,6,7,8-Hexachlorodibenzo-p-Dioxin |  |  | X |  | 
142 | 2,3,7,8-Tetrachlorodibenzo-p-Dioxin |  |  | X |  | 
143 | 2,3,4,6,7,8-Hexachlorodibenzofuran |  |  | X |  | 
144 | 1,2,3,4,6,7,8-Heptachlorodibenzofuran |  |  | X |  | 
145 | 1,2,3,4,7,8-Hexachlorodibenzofuran |  |  | X |  | 
146 | 1,2,3,7,8,9-Hexachlorodibenzofuran |  |  | X |  | 
168 | Dibenzo(a,h)anthracene gas |  |  | X |  | 
169 | Fluoranthene gas |  |  | X |  | 
170 | Acenaphthene gas |  |  | X |  | 
171 | Acenaphthylene gas |  |  | X |  | 
172 | Anthracene gas |  |  | X |  | 
173 | Benz(a)anthracene gas |  |  | X |  | 
174 | Benzo(a)pyrene gas |  |  | X |  | 
175 | Benzo(b)fluoranthene gas |  |  | X |  | 
176 | Benzo(g,h,i)perylene gas |  |  | X |  | 
177 | Benzo(k)fluoranthene gas |  |  | X |  | 
178 | Chrysene gas |  |  | X |  | 
181 | Fluorene gas |  |  | X |  | 
182 | Indeno(1,2,3,c,d)pyrene gas |  |  | X |  | 
183 | Phenanthrene gas |  |  | X |  | 
184 | Pyrene gas |  |  | X |  | 
185 | Naphthalene gas | X |  |  |  | 
1000 | CB05 Mechanism | X |  |  |  | 
1500 | CB6 Mechanism | X |  |  |  | 
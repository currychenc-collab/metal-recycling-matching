# Metal recycling in US manufacturing

**Data S1, version 1.0** accompanies *Material Matching and the Choice of Metal Recycling Destinations in US Manufacturing*.

The data describe manufacturers' reported transfers for metals recovery, local alternatives and destination choices. The historical panel covers 14,392 plant–original site–year observations from 2010 through 2024. Records from 2008 and 2009 initialize the two-year history. Forecast evaluations cover 2016 through 2024.

## Download the data

| File | Contents |
| --- | --- |
| [Data_S1.zip](./Data_S1.zip) | 120 data and results tables, a data guide, a file inventory and an event index for the matrix below |
| [Candidate_sites.npz](./Candidate_sites.npz) | 25 numeric, Boolean or text arrays describing 937,005 historical candidate rows for 505 two-year switches |

Use the **Raw** or **Download raw file** button on each file page. Alternatively, download the repository ZIP for both files together. After extracting Data_S1.zip, start with **Data_guide.md**. The three analyses have different units of observation. The 58,173 observations used to forecast joint reporting refer to receiver–bundle–years and can include repeated observations of the same receiver.

The primary source is the US Environmental Protection Agency's [Toxics Release Inventory Basic Plus data](https://www.epa.gov/toxics-release-inventory-tri-program/tri-basic-plus-data-files-calendar-years-1987-present). These files are research extracts and estimates. An observed transfer does not establish processing capacity, material compatibility or environmental benefits.

This repository contains data and documentation. The custom analysis code is available from the corresponding author upon reasonable request.

## File integrity

| File | SHA-256 |
| --- | --- |
| Data_S1.zip | `b5bff45c004558395bfe284bf5d15de2e860f10d706df751305eceb168a1d231` |
| Candidate_sites.npz | `3096580734db1205d9ca000f9290b6f85fc469e9dbf097ecefa00d22571817b9` |

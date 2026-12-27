# Tees Valley Public Sector Apprenticeship Target: a living dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25689855.svg)](https://doi.org/10.5281/zenodo.25689855)

The figures behind RCVDA's public sector apprenticeship target dashboard. The target asked public bodies to employ an average of at least 2.3% of their staff as new apprenticeship starts between 1 April 2017 and 31 March 2021. The dashboard covers 38 Tees Valley public bodies: 15 named bodies (five local authorities, four NHS foundation trusts, two fire and rescue services, Cleveland Police, one clinical commissioning group, the Tees Valley Combined Authority and Teesside University) and 23 academy trusts that run schools in the Tees Valley.

This repo is the live source the [`rcvda-apprenticeship-target`](https://github.com/rcvda/rcvda-apprenticeship-target) WordPress plugin reads over the jsDelivr CDN (`cdn.jsdelivr.net/gh/rcvda/tees-valley-public-sector-apprenticeship-target@main/data/apprenticeship-target-data.json`), with a bundled copy inside the plugin as a fallback.

## Files

- `data/apprenticeship-target-data.json`: the dashboard payload.
  - `meta`: source, method, target, years, England benchmarks (rates, and included-return starts and headcount), Tees Valley starts by delivery and by residence, and the basis notes.
  - `organisations`: for each body and year, prior-year headcount, starts, year-end headcount, DfE's percentage and status, and the 2017–21 cumulative rate with its starts and headcount.
  - `school_trusts`: academy trusts with open schools in the five Tees Valley councils, with their Tees school count, open schools outside Tees Valley, and whether the trust appears in the DfE 2021/22 file.
  - `notes`: general notes on the figures.
- `data/LICENSE`: the data licence (CC BY 4.0).

## Provenance

Organisation-level figures are from the Department for Education, *Apprenticeships and traineeships 2021/22*, underlying data for public sector target organisations (`underlying-app-pubsec-organisations-2022.csv`), which covers 2017/18 to 2021/22. England benchmarks use only returns DfE flags as included in its averages. The percentage is DfE's own measure (starts ÷ prior-year headcount), checked against every row of the file.

Tees Valley starts are from DfE's apprenticeship starts underlying data (2021/22 release). The delivery series counts starts delivered by providers in the five boroughs, all employers. The residence series counts starts by learner's home in the five boroughs, using the FE data library for 2017/18 and the 2021/22 release for later years.

School trust footprints come from the GIAS academy membership file (August 2026), matched by Companies House number to the Tees Valley school list (September 2026). Footprints are trust-wide, so a trust with schools outside Tees Valley is not a Tees figure.

Source data is Crown copyright, available under the Open Government Licence v3.0.

## Gaps and conventions

- Tees Valley Combined Authority and Teesside University do not appear in the DfE data for any year. NHS South Tees CCG has no rows in the 2021/22 file. No figures are shown or estimated for them.
- North Tees and Hartlepool's 2017/18 return was excluded by DfE as partial, so it is not shown.
- Maintained schools are counted within their local authority's return. The 23 academy trusts that made a return are named individually in the DfE file and counted as their own block; trusts with Tees Valley schools that do not appear in the DfE file are listed in `school_trusts` without figures.
- Cells and chart bars marked "missing" have no figure in the source for that year.
- The rate-by-year chart uses nine bodies with a return in every year, so each point compares the same bodies.
- Later years (2022/23 onwards) are being requested under the Freedom of Information Act 2000 and will be added when received.

## How it updates

There is no scheduled runner. The payload is updated by hand when a new DfE release or an FOI response arrives. jsDelivr caches `main` for up to about 12 hours, so the dashboard picks up a change within half a day of a push.

## Licensing

Data under `data/` is licensed under Creative Commons Attribution 4.0 International (CC BY 4.0), see `data/LICENSE`. Please cite as in `CITATION.cff`. The dataset's concept DOI (all versions) is [10.5281/zenodo.25689855](https://doi.org/10.5281/zenodo.25689855).

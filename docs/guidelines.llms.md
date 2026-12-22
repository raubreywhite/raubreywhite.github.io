Checklists as files

# Reporting guidelines

For papers written with the R package writeit

Each file holds the items of one published reporting checklist. [writeit](https://www.rwhite.no/writeit/) reads it and writes the filled-in checklist of a manuscript.

The text of each item is word for word that of the source. The head of each file names the article, its authors and the licence. The licence of a file is that of its checklist.

## Checklists

| Name | Study type | Version | Licence | Source | File |
|----|----|----|----|----|----|
| STROBE | Cohort, case-control and cross-sectional studies | 2007 | CC BY | [Article](https://doi.org/10.1371/journal.pmed.0040296) | [strobe.yml](guidelines/strobe.yml) |
| RECORD | Observational studies of routinely collected health data | 2015 | CC BY 4.0 | [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC4595218/) | [record.yml](guidelines/record.yml) |
| RECORD-PE | Drug studies with routinely collected health data | 2018 | CC BY 4.0 | [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC6234471/) | [record-pe.yml](guidelines/record-pe.yml) |
| TARGET | Observational studies that emulate a target trial | 2025 | CC BY-ND 4.0 | [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC13084563/) | [target.yml](guidelines/target.yml) |
| AGReMA | Mediation analyses of trials and observational studies | 2021 | CC BY-NC-ND 3.0 | [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC8974292/) | [agrema.yml](guidelines/agrema.yml) |
| TRIPOD+AI | Development or evaluation of clinical prediction models | 2024 | CC BY 4.0 | [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC11019967/) | [tripod-ai.yml](guidelines/tripod-ai.yml) |

## Get a file

Run these calls in the top folder of the project. The first lists the checklists and writes no file. The second writes `guidelines/strobe.yml`.

``` r
writeit::get_guideline()
writeit::get_guideline("strobe")
```

## Use your own file

Put your file in the folder `guidelines/` of the project, as `guidelines/<id>.yml`. The help page of [`read_guidelines()`](https://www.rwhite.no/writeit/reference/read_guidelines.html) gives its keys, and that function checks the file.

<hello@rwhite.no>

[GitHub](https://github.com/raubreywhite)[X](https://x.com/raubreywhite)[LinkedIn](https://no.linkedin.com/in/richard-white4)

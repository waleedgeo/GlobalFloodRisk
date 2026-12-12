<h1 align="center">Global Flood Risk</h1>

<p align="center"><strong>Global population exposure to flood-susceptible terrain</strong></p>

<p align="center">
  <a href="https://orcid.org/0000-0003-0006-2490">Mirza Waleed</a> and
  <a href="https://orcid.org/0000-0002-1576-1342">Muhammad Sajjad</a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25108595"><strong>Figure source data</strong></a> ·
  <a href="https://doi.org/10.5281/zenodo.20568218">GFSM v1 raster</a> ·
  <a href="https://doi.org/10.1038/s41597-026-08338-1">Companion paper</a>
</p>

## About the study

How does the share of people living on flood-susceptible terrain compare with the share of land it covers?

The study combines the five classes of the 30 m Global Flood Susceptibility Map (GFSM v1) with 2020 population estimates. It examines exposure from global to subnational scales, compares the susceptibility surface with independent flood observations, and uses SHAP to characterize the model’s driver regimes. The analysis also describes how exposure varies with age and local poverty.

> [!NOTE]
> The figure source data are available on Zenodo. The study paper, analysis code and reproducibility instructions will be linked here after publication.

## Inside the source-data archive

The [Version 1 archive](https://doi.org/10.5281/zenodo.25108595) includes CSV tables, a figure index, a data dictionary, and input-source information. Start with the figure index to find the table and analysis cohort behind each panel.

| Analysis | Included data |
| --- | --- |
| Population and land exposure | Susceptibility-class shares, country comparisons and first-level administrative summaries |
| Independent flood observations | Satellite comparison shares and map classes, Dartmouth Flood Observatory event coverage and uncertainty intervals |
| Model interpretation | Normalized SHAP contributions, clustering diagnostics and regime assignments for 192 modelling units |
| Vulnerability and hotspot ranking | Age- and poverty-linked exposure measures, ranking inputs and exposure summaries by driver regime |

For raster downloads, visualization and map documentation, use the [GFSM v1 dataset](https://doi.org/10.5281/zenodo.20568218), [interactive viewer](https://gfsm.waleedgeo.com) and [GFSM repository](https://github.com/waleedgeo/GFSM).

## Citation

For data from the figure archive, cite its versioned Zenodo record.

> Waleed, M. (2026). *Global population exposure to flood-susceptible terrain — figure source data* (Version 1) [Dataset]. Zenodo. [10.5281/zenodo.25108595](https://doi.org/10.5281/zenodo.25108595)

<details>
<summary>BibTeX</summary>

```bibtex
@dataset{waleed2026global_flood_exposure,
  author    = {Waleed, Mirza},
  title     = {Global population exposure to flood-susceptible terrain — figure source data},
  year      = {2026},
  version   = {1},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25108595},
  url       = {https://doi.org/10.5281/zenodo.25108595}
}
```

</details>

For use of the susceptibility raster, cite the [GFSM v1 dataset](https://doi.org/10.5281/zenodo.20568218) and its [data descriptor](https://doi.org/10.1038/s41597-026-08338-1).

## Related research

- **Global Flood Susceptibility Map.** Waleed et al. (2026), *Scientific Data*. The data descriptor documents the global 30 m map, its inputs and validation. [Read the paper](https://doi.org/10.1038/s41597-026-08338-1)
- **Flood susceptibility and exposure in Pakistan.** Waleed and Sajjad (2025), *International Journal of Disaster Risk Reduction*. A high-resolution study linking susceptibility mapping to population exposure. [Read the paper](https://doi.org/10.1016/j.ijdrr.2025.105442)
- **Scalability of flood-susceptibility models.** Waleed and Sajjad (2025), *Journal of Flood Risk Management*. A comparison of machine-learning methods for flood susceptibility in high-risk regions of Pakistan. [Read the paper](https://doi.org/10.1111/jfr3.13047)

## Reuse

The repository’s documentation is covered by the [MIT license](LICENSE). For reuse of datasets, see the terms and third-party attribution in each [Zenodo record](https://doi.org/10.5281/zenodo.25108595) and its accompanying documentation.

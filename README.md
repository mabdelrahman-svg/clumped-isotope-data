# clumped-isotope-data

A mirror of one file from a public Zenodo dataset of dual clumped-isotope (Δ47 and Δ48) measurements
of carbonates. The file is a byte-identical copy of the original; its SHA-256 checksum is in
`SHA256SUMS`.

## Original source

V. Schlidt, D. Evans, N. de Winter, M. Bernecker, I. Arndt, P. Staudigel, A. J. Davies, U. Brand,
W. Müller, J. Fiebig. Research data accompanying the manuscript *Most bivalves and gastropods calcify
indistinguishably from dual clumped isotope equilibrium*. Zenodo, 2025.
https://zenodo.org/records/14961837 (DOI 10.5281/zenodo.14961837).

Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/),
as stated on the Zenodo record. This mirror is redistributed under the same licence. All credit
for the data goes to the authors above. No file has been modified.

This mirror exists because Zenodo blocks some automated link checkers. Download from Zenodo if
you can.

## File (`data/`)

`Supplementary Table S2.xlsx`, an Excel workbook with five sheets:

| Sheet | Contents |
|---|---|
| `params` | Constants used in the processing, including the nominal Δ47 and Δ48 values of the anchor gases |
| `replicates` | One row per replicate analysis: `UID`, `Session`, `Sample`, working-gas composition (`d13Cwg_VPDB`, `d18Owg_VSMOW`), `d45`-`d49`, bulk `d13C`/`d18O`, raw and final `D47`/`D48`, `Timetag`, `Project`, `Type` |
| `summary` | Per-sample means and uncertainties (N, δ13C, δ18O, Δ47, Δ48 and derived temperatures) |
| `session47` | Per-session standardisation parameters for Δ47 |
| `session48` | Per-session standardisation parameters for Δ48 |

Column descriptions are taken from the sheet headers; see the Zenodo record and the article for
their full definitions.

Check the file after cloning:

```bash
sha256sum -c SHA256SUMS
```

Zenodo holds two further files (`Supplementary Table S1.xlsx`, `Supplementary Table S3.xlsx`) that
are not mirrored here.

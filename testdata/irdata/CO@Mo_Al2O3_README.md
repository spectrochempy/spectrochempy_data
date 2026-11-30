# CO adsorption isotherm at 100 K on sulfided Mo/Al₂O₃

`CO@Mo_Al2O3_raw.SPG` is the original OMNIC group file of the CO adsorption
isotherm. It contains two kinds of spectra, which SpectroChemPy returns as two
datasets with `scp.read_omnic(..., allow_inconsistent_x=True)`:

- 24 absorbance spectra: the activated solid under vacuum (index 0), then 23
  spectra recorded after successive CO doses;
- the single-beam background spectrum used to compute them.

`CO@Mo_Al2O3_pressures.csv` gives, for each absorbance spectrum in file
order, its OMNIC title, its acquisition time (UTC), the CO equilibrium
pressure in Torr read from the title, and whether the spectrum was recorded
at adsorption equilibrium. The pressure of spectrum 9 is corrected from
0.26 to 0.026 Torr (see the `note` column). Spectra 1 to 4 were recorded
before equilibrium was reached and are not used for the isotherm.

`CO@Mo_Al2O3.SPG`, in the same folder, contains difference spectra derived
from these data in OMNIC: each spectrum minus the spectrum of the activated
solid, with a linear baseline correction.

## Provenance

Oliviero, Travert, Dominguez Garcia, Chen & Maugé, “Catalysis by sulfides:
Advanced IR/CO spectroscopy for the identification of the most active sites
in hydrodesulfurization reactions,” *Journal of Catalysis* (2021),
[doi:10.1016/j.jcat.2021.02.018](https://doi.org/10.1016/j.jcat.2021.02.018),
Fig. 2A.

Spectra recorded on 18 October 2016 at the LCS (Normandie Université,
ENSICAEN, UNICAEN, CNRS, Caen) with a Nicolet Magna 550 FTIR spectrometer (MCT
detector). The Mo/Al₂O₃ wafer was sulfided in situ at 623 K under 10 % H₂S/H₂,
evacuated at 623 K, then cooled to 100 K under high vacuum before CO was
introduced. Published with the agreement of A. Travert, co-author of the
article.

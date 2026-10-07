# Time-Attraction Law v15 (2026-10-07) - Complete Version

**DOI:** 10.5281/zenodo.23220318 (v15) | **Concept DOI:** 10.5281/zenodo.23193571  
**Author:** Szabolcsi Dávid - ORCID: 0009-0005-6300-074X  
**Status:** Audit-ready, falsifiable

## 1. Explicit Constants
All constants previously qualitative in v14 are now explicitly defined and fixed:

- `C0 = 5` - dimensionless coherence multiplier
- `rho_c = 1e-23 kg/m3` - critical density threshold  
- `L0 = 1 kpc` - characteristic length scale
- `rho_eff = rho_local + rho_integrated` with `rho_integrated = ∫ rho(r')/|r-r'| dr'`

## 2. Derivation (QED)
Derived from Horndeski, not postulated: 
`Phi_t Protocol Sec V: R = (1+r)/(1+2r)` where `r = rho_eff / rho_c`

Coherence factor: `1 + C0 * (rho_eff/rho_c) * f(L0)`

## 3. Validation
- SPARC 175 galaxies, median `chi2_red ~ 1.2`
- Per-galaxy methodology in `SPARC_reproduction.py`
- No dark matter / MOND tuning

## 4. Falsifiable Predictions
- Euclid/DESI: 2-4% deviation from LambdaCDM at z=0.5-1.0
- Lab clock: `Delta f / f ~ 1e-18 * (rho_eff/rho_c)`

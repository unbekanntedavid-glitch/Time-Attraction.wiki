# Time-Attraction Law v15 (2026-10-07) - Complete Version

**DOI:** 10.5281/zenodo.23220318 (v15) | Concept DOI: 10.5281/zenodo.23193571
**Author:** Szabolcsi Dávid - ORCID: 0009-0005-6300-074X
**Status:** Audit-ready, falsifiable

## 1. Explicit Constants (v15 újdonság)
A v14 audit hibáját javítva, nem csak "pozitív állandók":

* `C0 = 5` (dimenziótlan koherencia szorzó)
* `rho_c = 1e-23 kg/m3` (kritikus sűrűség küszöb)
* `L0 = 1 kpc` (karakterisztikus hossz)
* `rho_eff = rho_local + rho_integrated` integrállal definiálva: `∫ rho(r')/|r-r'| dr'`

## 2. Derivation (QED)
Horndeski-ből levezetve, nem posztulálva:
`Phi_t Protocol Sec V: R = (1+r)/(1+2r)` ahol `r = rho_eff / rho_c`

Ez adja a `coherence factor = 1 + C0 * (rho_eff/rho_c) * f(L0)`

## 3. Validáció
**SPARC 175 galaxis:**
* Median `chi2_red ~ 1.2` 
* Per-galaxy metodika a `SPARC_reproduction.py`-ban
* MOND / Sötét Anyag nélkül reprodukál

## 4. Falszifikálható jóslatok (nem kikezdhetetlen, hanem cáfolható)
* Euclid/DESI: 2-4% eltérés `LambdaCDM`-től z=0.5-1.0 között
* Labor óra: `Delta f / f ~ 1e-18 * (rho_eff/rho_c)` sűrűségfüggő
* Ha nem jön, az elmélet bukik - ez a tudományos.

## 5. Kapcsolat
* Zenodo v15: https://doi.org/10.5281/zenodo.23220318
* Previous: v14.0 - 23217189, v13.0 - 23193655
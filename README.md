# Secular parallax beyond the Local Group from resolved stars in Gaia DR4: data products

Data products of Zhang & Wechsler (2026), "Secular Parallax beyond the Local Group from Resolved Stars in Gaia DR4".
All values are derived from Gaia DR4 with the analysis described in the paper.

## Files

### `galaxies.csv`, `galaxies.mrt`
The 80 galaxies of the dipole sample: the machine-readable version of Table 3 of the paper, at full precision.
`galaxies.mrt` is in the AAS machine-readable format (with units and descriptions); `galaxies.csv` has the same content.

| Column | Unit | Description |
|---|---|---|
| `name` | | Galaxy name |
| `ra`, `dec` | deg | Position (J2000) |
| `l`, `b` | deg | Galactic coordinates |
| `dist` | Mpc | Adopted distance |
| `R26` | arcmin | Optical radius (Holmberg isophote) |
| `N_in` | | Selected Gaia DR4 sources inside R26 |
| `N_ann` | | Selected sources in the foreground annulus (2–3 R26) |
| `N_mem` | | Number of members, f N_in |
| `f_mem` | | Member fraction of the mixture fit |
| `s` | | Error-inflation factor of the members |
| `pmra`, `pmdec` | µas/yr | Galaxy proper motion (pmra includes cos Dec), with the Gaia-CRF4 quasar field subtracted |
| `pmra_error`, `pmdec_error` | µas/yr | Statistical errors, multiplied by eta = 1.10; they do not include the 15 µas/yr floor or the other terms of the covariance (Section 3.5 of the paper) |
| `pmra_pmdec_corr` | | Correlation coefficient of pmra and pmdec |
| `pmra_qso_field`, `pmdec_qso_field` | µas/yr | Quasar-field PM that was subtracted (add it back to recover the PM in the Gaia DR4 frame) |
| `sigma_rot` | µas/yr | Error term for unmodeled internal rotation (0 where rotation is fitted) |
| `rot_fit` | | 1 if the PM is from the joint center-of-mass + rotation fit (galaxies with N_mem ≥ 200), else 0 |
| `vrot`, `vrot_error` | km/s | Fitted rotation speed and its error (sign gives the sense; empty if not fitted) |
| `group` | | Group used for the peculiar-velocity covariance (merged main-disturber chains) |

### `members.csv.gz`
Every selected Gaia DR4 source inside R26 of the 80 galaxies (20,583 sources), with its membership probability.

| Column | Unit | Description |
|---|---|---|
| `source_id` | | Gaia DR4 source identifier |
| `galaxy` | | Galaxy name (as in `galaxies.csv`) |
| `ra`, `dec` | deg | Gaia DR4 position |
| `phot_g_mean_mag` | mag | Gaia G magnitude |
| `bp_rp` | mag | G_BP − G_RP color (empty if not available) |
| `r_R26` | | Distance from the galaxy center in units of R26 |
| `p_mem` | | Membership probability: posterior weight of the member component of the mixture model |

Sources are selected as in the paper: five- or six-parameter solutions, G < 21, |parallax/error| < 3, |PM| < 5 mas/yr.
The sum of `p_mem` over a galaxy is close to, but not identical to, `N_mem` = f N_in, because f is constrained also by the
number of annulus sources.

## Citation
Please cite Zhang & Wechsler (2026) and the Gaia DR4 papers listed there.

## License
These data products are released under the Creative Commons Attribution 4.0 International License (CC BY 4.0,
https://creativecommons.org/licenses/by/4.0/). They are derived from Gaia DR4 data of the European Space Agency.

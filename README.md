# Monte Carlo Lab: an interactive teaching dashboard

**Author:** Dr. Florencia Renteria del Toro

A single-file, dependency-free HTML dashboard for learning Monte Carlo methods in radiation transport. Everything runs in the browser, so there is no server, build step or installation.

## Modules

| Tab | What students do | Built-in check |
|---|---|---|
| π & convergence | Estimate π with several independent seeds; log–log convergence plot | Error follows 1.642/√N; about 95% of runs fall within 2σ |
| Sampling lab | Inverse-transform free paths, s = −ln(1−ξ)/μ; rejection sampling of Klein–Nishina | Mean path = 1/μ; P(s>L) = e^(−μL); measured against theoretical rejection efficiency |
| Slab random walk | One-speed photons in a scattering and absorbing slab, with drawn tracks | With c = 0, T = e^(−μₜL); T + R + A = 1; build-up factor |
| Variance reduction | Analog against importance sampling for deep penetration; exact R(μ′) curve | Biased estimate within 2σ of exact; measured R against theoretical R |
| Calculators & checks | Attenuation (HVL, TVL, mean free path), Compton kinematics, histories planner, analysis of pasted scores | "Check my answer" accepts values within 1% |
| Glossary | 59 searchable terms in 10 categories, with formulas and "Try it" links to the matching module | A–Z index, category filter, search with highlighting |

All simulations use a seeded generator (xoshiro128** via SplitMix32), so results can be reproduced.

## Publish with GitHub Pages

1. Create a new public repository, for example `monte-carlo-lab`.
2. Upload `index.html` and this `README.md` to the root of the repository (**Add file → Upload files → Commit**).
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/monte-carlo-lab/`.
5. Link straight to a tab with a hash, for example `…/monte-carlo-lab/#vr` (tabs: `home`, `pi`, `sampling`, `walk`, `vr`, `calc`, `glossary`).

You can also open `index.html` locally by double-clicking it.

## Notes for instructors

- The default μ/ρ in the attenuation calculator is a placeholder. Have students look up the real values in [NIST XCOM](https://physics.nist.gov/PhysRefData/Xcom/html/xcom1.html).
- The slab random walk is a deliberately simplified one-speed, isotropic-scattering model for teaching. It is not a substitute for a production code such as GATE or Geant4.
- The score analyser accepts per-history outputs, for example from GATE runs, and compares history-by-history and batch standard errors.

## References

- Metropolis N., Ulam S. (1949). The Monte Carlo Method. *J. Am. Stat. Assoc.* 44(247), 335–341.
- Allison J. et al. (2016). Recent developments in Geant4. *Nucl. Instrum. Methods Phys. Res. A* 835, 186–225. doi:10.1016/j.nima.2016.06.125
- Sarrut D. et al. (2025). The new GATE 10 Monte Carlo particle transport simulation software, Part I. arXiv:2507.09842
- OpenGATE: https://github.com/OpenGATE/opengate
- Berger M.J. et al. XCOM: Photon Cross Sections Database, NIST SRD 8. doi:10.18434/T48G6X

## Licence and citation

© 2026 Dr. Florencia Renteria del Toro. Choose a licence when you create the repository (MIT or CC BY 4.0 are common choices for teaching material).

Please cite as: Renteria del Toro, F. (2026). *Monte Carlo Lab: an interactive teaching dashboard for Monte Carlo radiation transport.* GitHub repository.

<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
CIRCUIT-PHOTONICS — repository foundation
-->

<p align="center">
  <img src="docs/assets/circuit-photonics_header.png" width="1280" alt="Circuit Photonics: Optical design semantics, including wavelength, mode, polarisation, loss and electrical coupling">
</p>

# Circuit Photonics

[![Repository correctness](https://github.com/anulum/circuit-photonics/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/circuit-photonics/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![REUSE status](https://api.reuse.software/badge/github.com/anulum/circuit-photonics)](https://api.reuse.software/info/github.com/anulum/circuit-photonics)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/17588/badge)](https://www.bestpractices.dev/projects/17588)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24984874.svg)](https://doi.org/10.5281/zenodo.24984874)

Circuit Photonics is being built as the conditional specialist repository for integrated silicon and silicon-nitride photonic circuits — executing `gdsfactory` waveguide layout and bend-curvature design-rule checks, separate-process `Meep` finite-difference time-domain verification, coupled 3D thermo-optic crosstalk sign-off and `sax` statistical wavelength/phase corner sweeps — completely deterministically without requiring AI. This checkout contains repository validation tooling and documentation only. Full foundation qualification is in progress. There is no installed photonic layout builder, FDTD verification runner, S-matrix corner analyser or qualified record schema.

Circuit Photonics is part of the **SC Neuromorphic Computing Systems** group (SC-NEUROMORPHIC-COMPUTING-SYSTEMS). The [group and project map](docs/ecosystem.md), shared by every repository of the group, shows the whole programme and where this repository sits in it.

<p align="center">
  <a href="docs/ecosystem.md"><img src="docs/assets/sc_neurocore_group_map.svg" width="960" alt="Group map of the SC Neuromorphic Computing Systems programme: every repository and where it sits"></a>
</p>

**What does not exist yet:**

- a waveguide layout generator, FDTD runner or photonic circuit corner analyser;
- a registered runtime record schema;
- any migrated optical module or photonic mask layout.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Photonic view | Parametric `gdsfactory` waveguide, grating/edge-coupler, Mach-Zehnder, microring and photodetector layout, layer map, minimum bend-radius/gap rules and port coordinates |
| Photonic result | 3D `Meep` FDTD transmission/reflection spectra, dispersion, insertion-loss and thermo-optic phase-shift matrices, coupled thermal crosstalk margins and `sax` circuit-level wavelength/fabrication-variation corner bounds |

**Static imports:** only Circuit Core and Circuit Technology.

**Records read without importing domain code:**

| Source | Records consumed |
|---|---|
| Circuit Core and Circuit Technology | entity references, design views, operation profiles, system budgets and technology profiles |
| Circuit Assembly | fibre-array, edge/grating coupler and package alignment views |
| Circuit Fields | 3D electro-thermal hotspot and heater crosstalk results |
| Circuit Flow and Circuit Learning | design-step learning records and grader bundle specifications |

**Capability registration and handoffs:** Registers under the specialist tool-profile manifest with Circuit Core, feeds photonic views and electro-optic S-matrix results to Circuit Physical, Circuit Assembly, Circuit Mixed-Signal and Circuit Acceptance, and receives generic photonic layer and FDTD modules split from SC-NeuroCore.

**Explicit non-claims and operating boundaries:**

- Every photonic layout, FDTD and S-matrix corner step completes deterministically without machine learning.
- Neural inverse-design geometry proposals are never accepted directly: every candidate geometry must pass separate-process `Meep` (`GPL-2.0`) 3D FDTD simulation, `gdsfactory` minimum-bend/width curvature DRC, 3D thermo-optic crosstalk checks and `sax` (`Apache-2.0`) statistical phase/wavelength corner sweeps.
- `Meep` (`GPL-2.0`) executes strictly as a separate child process over file boundaries.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every future domain artefact will carry the platform's common provenance envelope, its source and environment digests, its confidentiality compartment and its explicit verification boundary. None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

**Not claimed:**

- a hosted service or released package;
- a performed simulation, hardware measurement or sign-off verdict.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<!-- standards:start -->
<!-- tier0v2:hand-written pending-regeneration -->
## Standards

**Implements:** REUSE · SPDX 2.1 · CycloneDX 1.6 · CFF 1.2.0 · OpenSSF Best Practices (passing)

**Practices:** typed (mypy strict) · tested with 100 % statement and branch coverage · CodeQL · Bandit · Gitleaks · dependency-audited · hash-locked dependencies · independently reviewed. Details in [PRACTICES.md](PRACTICES.md); full statement with evidence in [COMPLIANCE.md](COMPLIANCE.md).
<!-- standards:end -->

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-11-22. Requests for permission: contact the
rightsholder through the contact listed in this repository.

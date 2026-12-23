# automated-mesoporous-silica: session guide

Read this first in every session, and update it when the status changes. Status as of 2026-12-22, from the repository itself.

## What this is

Code and data for the published paper [Accelerated sol–gel synthesis of nanoporous silica](https://doi.org/10.1039/d5dd00274e) (*Digital Discovery*, 2025): Science Jubilee synthesis linked to X-ray scattering. Archived on [Zenodo](https://doi.org/10.5281/zenodo.16994906).

## Objectives

Keep the published work reproducible. Next steps are not written down in this repository. **Ask Lilo Pozzo or the maintainer before starting new work.**

## Status

**Published and complete.** Last change 2026-11-23, documentation only.

## Where things are

| Folder | Contents |
|---|---|
| `synthesis_experiment_files/` | Notebooks, compositions and logs, automated and batch |
| `Tutorial/` | Step-by-step walk-through: start here |
| `usaxs_integration/` | Beamline link, APS 12-ID-E |
| `scattering_data/` | Raw and reduced data |

## Working here

Install [science-jubilee](https://github.com/machineagency/science-jubilee) in the same environment. Start with `Tutorial/tutorial.md`.

## Known gaps

None noted.

## Rules

- **Never move a real robot without a clear go-ahead for that run.** Test in simulation first. The person at the machine starts it, with a hand near the emergency stop.
- Never invent offsets, calibration values or concentrations. They are measured at the machine.
- Changes go through a branch and a pull request. The maintainer decides what is merged.
- Follow the group's [repository guide](https://github.com/pozzo-research-group/.github/blob/main/REPOSITORY_GUIDE.md). No passwords, raw data or large files.
- **Do not rename, move or edit published data and folders:** the paper cites them. New work belongs in a new repository.

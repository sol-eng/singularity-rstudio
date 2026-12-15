# Change Log
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).
 
## [0.1] - 2021-12-15
  
### Added

First version of the Singularity/RStudio Workbench integration 
					using the SLURM launcher
 
### Changed
  
### Fixed
 
## [0.2] - 2021-12-20 
 
### Added

- Integrating SLURM installation into docker container for Workbench 
  as well into Singularity container for r-session-complete
- Deferring [configless SLURM](https://slurm.schedmd.com/configless_slurm.html) to a later time.
   
### Changed
 
### Fixed

- Preventing possible issues when bind-mounting SLURM installation from the submit node into the RSW docker images (e.g. software dependencies, incompatible linux distributions, ...) by building SLURM from sources during container build time   

## [Unreleased]

### Added

- `content-base` container recipes (Dockerfile and Singularity definition file for every supported distribution) that mirror `r-session-complete` without the Workbench session components. CI builds and tests both flavors.

### Changed

- Moved the install scripts from `data/r-session-complete/scripts` to `data/scripts` so they are shared between `r-session-complete` and `content-base`. The docker-compose build context of `r-session-complete` is now `data/`.
- Removed R 4.6.1 from the default `R_VERSION_LIST` (default is now R 4.5.3) because the R package installation in `run.R` fails for it: `BiocParallel` 1.46.0 does not compile against `BH` 1.93, and `textshaping` 1.1.0 does not compile against the harfbuzz of RHEL/Rocky 8.

### Fixed

- Container builds now fail immediately if installing an R version or running `run.R` fails. Previously an error for any but the last R version was ignored and only surfaced later as a failing test.

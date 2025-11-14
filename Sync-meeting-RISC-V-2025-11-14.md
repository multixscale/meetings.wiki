### goals by end of 2026

- RISC-V installations in software.eessi.io
	- CPU targets:
		- riscv64/generic
		- riscv64 w/ vector (riscv64 profile)
			- Banana Pi https://docs.banana-pi.org/en/BPI-F3/BananaPi_BPI-F3
	- "experimental" (since we won't have full set of software as we do for other CPU targets)

### Task 1.4

- functionality in LLVM compiler will be implemented (for Fortran)
	- => LLVM toolchain in EasyBuild
		- cfr. framework PR for Davide
	- => pre-release installations of LLVM?
		- use local fork from EPI used at BSC?
			- currently based on 20.1
			- problems being discovered can be fixed in scope of MultiXscale
		- implies using very recent releases of LLVM
- apps of interest => key apps in MultiXscale (Espresso, LAMMPS, waLBerla)
	- performance analysis
	- co-design of compiler/runtime/apps
- updates via bot : OK already?
- EESSI test suite on RISC-V => ticks WP5 box => SURF? (4 PMs)

### Milestone 7

"Compiler toolchain for RISC-V deployed in
shared software stack" by M42 (June 2026)

- basically already done with GCC, doesn't need to be LLVM
- aim for having *something* installed for riscv64/generic with GCC (and LLVM) toolchain
	- ideally for at least one of MultiXscale key apps
	- base for performance comparison: LLVM vs GCC, EPI LLVM vs LLVM release

### Deliverable D1.6 – Advances of RISC-V Ecosystem

"Report on improvements to RISC-V software ecosystem"
due M48 (Dec 2026)
-> see https://www.overleaf.com/project/65784e7c31c01004ca1d0246

### Notes

- PR Julian to EasyBuild framework
	- https://github.com/easybuilders/easybuild-framework/pull/5029
- PR Julian for archdetect
	- https://github.com/EESSI/software-layer-scripts/pull/122
	- wait with merging this until we have software in place?
- suffix for EESSI version in RISC-V bot isn't working, do we really need it?
	- probably not, toolchain can be used to "iterate"
	- rebuilds in dev.eessi.io or riscv.eessi.io are OK
	- introduce `$EESSI_SOFTWARE_LAYER_VERSION_SUFFIX`?
		- can be dropped it also this approach turns out to be too messy

### Next steps

- (Kenneth) merging Julian's framework PR
- (Kenneth) LLVM toolchain support in EasyBuild (v5.2.0)
	- framework PR by Davide
	- easyconfigs for LLVM toolchain
	- software installed with that toolchain
- (Bob) look into version suffix support (or conclude to drop it)
- (Juilian) trying that toolchain on RISC-V
	- Julian will need some advice from Bob on this
		- Bob will make example PR to get EasyBuild/5.2.0 installed for RISC-V
			- see also https://github.com/EESSI/dev.eessi.io-riscv/pull/1
		- (Julian) can already be explored now with `foss/2025a`
- next meeting
	- Thu 18 Dec'25 - 16:00-17:00 CET => Bob
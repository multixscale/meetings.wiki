# MultiXscale WP1+WP5 sync meetings

- Monthly, every 2nd Tuesday of the month at 10:00 CE(S)T
- Notes of previous meetings at https://github.com/multixscale/meetings/wiki

---------------------------

## Next meetings

- Tue 13 Feb 2024
- Tue 12 March 2024

---------------------------

## Agenda/notes 2024-01-09

attending: Kenneth + Lara (HPC-UGent), Thomas + Richard (UiB), Helena + Susana + Nadia + Elisabeth (HPCNow!), Alan (UB), Bob + Pedro (RUG), Julian (BSC), Maxim + Satish (SURF)

- project planning overview: https://github.com/orgs/multixscale/projects/1

### Deliverables due M12

* including:
    * D1.1 – Report on shared software stack ([planning issue #101](https://github.com/multixscale/planning/issues/101))
    * D1.2 – Plan for the design of a portable test ([planning issue #102](https://github.com/multixscale/planning/issues/102))
    * D5.1 Community contribution policy and GitHub ([planning issue #108](https://github.com/multixscale/planning/issues/108))
    * D5.2 Support portal ([planning issue #28](https://github.com/multixscale/planning/issues/28))
* all submitted in time (sent to SC on 13 Dec 2023)
* submitted by Neja on 28 Dec 2023
* available via https://www.multixscale.eu/deliverables

### WP1

* installing MultiXscale apps in EESSI ([planning issue #3](https://github.com/multixscale/planning/issues/3))
    * target milestone moved to M15
    * only 1 out of 5 installed in `software.eessi.io`
    * ESPResSo + OpenFOAM + LAMMPS (only) installed in EESSI pilot
    * walBerla is WIP, hanging sanity check (MPI issue)
* initial support for NVIDIA GPUs is in place ([planning issue #1](https://github.com/multixscale/planning/issues/1))
    * see docs at https://www.eessi.io/docs/gpu
    * runtime parts of CUDA 12.1.1 installed
    * CUDA-Samples installed as first GPU software (cfr. [software-layer PR #434](https://github.com/EESSI/software-layer/pull/434))
    * implement low level test for GPU ([planning issue #111](https://github.com/multixscale/planning/issues/111)) not started yet, moved to M15
    * overview of next steps in https://github.com/EESSI/software-layer/issues/375#issuecomment-1864599433
    * this is just a starting point, several open issues from this point forward
        * how to deal with software installations that require a GPU at install time?
        * multi-node GPU support when libfabric is needed
    * which GPU apps to target next?
        * OSU Microbenchmarks (to test multi-GPU support)
        * GROMACS (fat install w.r.t. CUDA compute capabilities)
        * ESPResSo
* OSU MicroBenchmarks test ([planning issue #30](https://github.com/multixscale/planning/issues/30))
    * moved to M15, still WIP
    * see https://github.com/EESSI/test-suite/pull/54, ready to test/merge

### WP5

* support rotation ([planning issue #27](https://github.com/multixscale/planning/issues/27))
    * in place: https://gitlab.com/eessi/support/-/wikis/Rotation-schedule
- support portal
    - in production @ https://gitlab.com/eessi/support
    - weekly support meetings on Tuesday
    - support rotation: 1 partner primary responsible for 2 weeks
    - support effort in scope of Task 5.4: ~1FTE (across all partners)
        - partner on rotation is expecte to do ~0.5FTE during 2 weeks
- next steps for bot implementation
    - GitHub App (v0.3): improve ingestion workflow ([planning issue #99](https://github.com/multixscale/planning/issues/99))
        - cfr. effort in NESSI to bundle tarballs before deploying
        - support for additional deployment actions like 'overwrite', 'remove'
    - make bot fully agnostic to EESSI
        - no hardcoding of EESSI software-layer in deploy step
    - separate test step (in between build + deploy)
    - also support GitLab repos (would be interesting in scope of EuroHPC, CASTIEL2, CI/CD)
    - additional effort on bot fits under Task 5.4 (providing support to EESSI)
    

### WP6

- tutorial proposals submitted to ISC'24
    - Magic Castle: Terraforming the Cloud to Teach HPC
    - Efficient Software Distribution for HPC: an Introduction to CernVM-FS
    - Streaming Optimised Scientific Software: an Introduction to EESSI
    - acceptance notification expected by 9 Feb 2024
    - call for BoF session at ISC'24 is still open...
        - deadline 10 Jan 2024
- Intro to HPC tutorial by Alan
    - collaboration with BioNT project
    - Magic Castle + EESSI
    - see https://www.cecam.org/workshop-details/1270

### WP7

- MultiXscale website will be down for a few days for maintenance
    - Petra Papez (NIC) will be working on this
    - was done during Christmas holidays
- invitation to join in TeraTec forum
    - see https://www.forumteratec.com
    - 29-30 May 2024 in Paris
    - updates on our participation?
    - Susana will check with Neja on this
- EuroHPC Summit 2024 (Antwerp (Belgium), 18-21 Mar'24)
    - (digital) poster or "technology showcase"?
    - EESSI/MultiXscale swag? (coffee mugs would be cool...)

### WP8:

- First periodic report [#130](https://github.com/multixscale/planning/issues/130)
    - deadline for WP leaders to give update on progress: 8 Jan'24
    - SC meeting in Barcelona this week to prepare project review
    - online sync meeting on Wed 10 Jan'24 at 11:00 CET w.r.t. preparing project review, incl. agenda, who speaks, etc.
    - impact section is important, since that's not covered in the deliverables
    - financial reporting
        - officially due end of Feb'24 in EU portal
        - rough figures would be useful for SC (on PMs spent + travel costs)

- CASTIEL2
    - EESSI + CernVM-FS were explicitly mentioned in CASTIEL2 deliverable D5.8
    - CASTIEL2 will provide template presentation for project review

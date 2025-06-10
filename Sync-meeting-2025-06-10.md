# MultiXscale WP1+WP5 sync meetings 

- Monthly, every 2nd Tuesday of the month at 09:30 CE(S)T
- Notes of previous meetings at https://github.com/multixscale/meetings/wiki

---------------------------

## Next meetings

- Tue 1 July 2025 09:30 CEST
    - rescheduled from 8 July
- Tue 12 August 2025 09:30 CEST
- Tue 9 September 2025 09:30 CEST
    - 3 days before review

---------------------------

## Agenda/notes 2025-06-10

attending:
- Petra
- Kenneth
- Alan
- Susana + Giulia
- Pedro + Bob
- Caspar + Satish
- Richard

### General

- Alan got in touch with EOSC to set up a call
    - intro presentation on EESSI
    - Azure resources for EESSI got funded via EOSC OCRE call in the past
    - EOSC now has own resources via "EOSC Nodes"
        - VMs, storage, open-source dropbox, etc.
    - no "big" resources available for EESSI build infrastructure
    - suggestion to leverage EESSI to provide shared software stack on EOSC Nodes
        - maybe can be added to their default VM images?
    - ton of people from European Commission in CC to doodle to schedule the call
    - Caspar: would be worth keeping SURF person in the loop here that proposed to make EESSI available on one of the EOSC Nodes

### Deliverables due M30

- D1.4 Support for emerging system architectures
    - When to count # software installed?
        - Pick at date, mention it
    - reference needed for changes in ROCm that make our life easier
        - compat guarantee between ROCm & GPU driver version
        - Alan can provide the reference
- D1.5 Portabe test suite for shared software stack
    - One section that was moved to D5.3 by Satish
    - => ready for final review (by Kenneth, then handover to Alan)
- D5.3 Report on testing
    - conclusion should also mention Tier-0
    - => ready for final review (by Kenneth, then handover to Alan)
    - should merge https://github.com/EESSI/docs/pull/474 placeholder page

### WP status updates

- WP status updates
    - [SURF] WP1 Developing a Central Platform for Scientific Software on Emerging Exascale Technologies
        - [RUG] T1.2 Extending support (starts M9, due M30)
            - ROCm
                - WIP easyconfigs in https://github.com/bedroge/eb-rocm
                    - failure in "empty" container were fixed
                - fixes for LLVM easyblock to build on top of EESSI merged: https://github.com/easybuilders/easybuild-easyblocks/pull/3741
                - ROCm 6.4 is still based on top of LLVM 19, so doesn't include new `flang` Fortran frontend yet
                - ROCm 7.0 already being worked on, ETA 2025H2, see https://www.phoronix.com/news/AMD-ROCm-7.0-HIP-Plans
        - [BSC] T1.4 RISC-V (starts M13)
            - get in touch with BSC w.r.t. work planned
            - adding LLVM to EESSI as a trigger
            - => Caspar to schedule call
        - [SURF] T1.5 Consolidation (starts M25)
            - new EESSI 2025.06 version, adopt 2024a toolchains
            - PRs from EuroHPC CoEs
                - to EasyBuild for openCARP + Ginkgo
                - to EESSI for Ginkgo + MAQAO
                    - also MTW (based on waLBerla), WIP by Pedro, see https://gitlab.com/eessi/support/-/issues/137
    - [UGent] WP5 Building, Supporting and Maintaining a Central Shared Stack of Optimized Scientific Software Installations
        - [SURF] T5.2 Monitoring/testing (starts M9)
            - tile-based view is not served yet, WIP by Maxime
            - OpenFOAM test being implemented by Satish: https://github.com/EESSI/test-suite/pull/243
                - based on exaFOAM
        - [UGent] T5.4 support/maintenance (starts M13)
            - in touch with RAL on them hosting a Stratum 1 mirror for EESSI
            - Kenneth is also talking to CSC to host Stratum 1 mirror for EESSI under EFP umbrella
            - EESSI is being adopted at MUSICa in Austria, see https://docs.vsc.ac.at/software/eessi
    - [UB] WP6 Community outreach, education, and training
        - EESSI webinars
            - Kenneth will send info to Petra for periodic report (due end of Aug'25)
        - ISC'25
            - Helana talking in POP3 workshop + at EuroHPC booth
                - see https://www.multixscale.eu/2025/06/06/multixscale-at-isc25-hamburg-germany-10-13-june
            - other attendees: Henk-Jan (RUG), Maxime (SURF)
                - Maxime is doing EESSI demo at SURF booth
        - EuroHPC User Days in Copenhagen 30 Sept + 1 Oct
            - EESSI hackathon same week?
            - maybe via Anders Sune Pedersen?
            - via NCC Denmark, get CASTIEL2 to cover costs of venue
    - [HPCNow] WP7 Dissemination, Exploitation & Communication
        - short blog post on MUSICA adopting EESSI: Kenneth/Alan can get in touch with Adam on touch, with Susana in the loop
        - also add them to https://www.eessi.io/docs/systems
        - HPCKP'25
            - talk by Alan + Helena were recorded
            - talk by Valentin on CernVM-FS, with focus on EESSI
            - HPCKP'25 slides + recordings will be available eventually via https://hpckp.org/talks/
        - InsideHPC interview with Lara
            - https://insidehpc.com/2025/05/vanguards-of-hpc-ai-ghent-universitys-lara-peeters-uses-hpc-to-fuse-image-analytics-and-art/
        - European Researchers Night (Sept'25)
            - Susana will get in touch with researchers in MultiXscale
        - interview with Jean-Noël, to post on MultiXsale website + socials
            - Petra plans to record on Friday

### Sustainability

- updates by Giulia
    - reached out to legal consultancy on getting advice on (options for) establishing legal entity for EESSI + scientific works being done in MultiXscale
        - Giulia is meeting them soon
        - need to try and avoid to get very generic input...
        - feed them what we've considered already
            - EDIC/ERIC: what it involves, how difficult, etc.
            - Linux Foundation project: legal impact, software vs services, ...
    - in touch with other CoEs on sustainability
        - will work on shared white paper, first draft prepared
        - triggered by BioExcel
        - also Excellerat, CHeese, etc. involved
    - should also be mentioned in periodic report

### Next meeting

- Tue 1 July, 09:30 CEST

---------------------------

## Notes of previous meetings

see https://github.com/multixscale/meetings/wiki

----------------------------

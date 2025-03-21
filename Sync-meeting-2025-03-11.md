# MultiXscale WP1+WP5 sync meetings 

- Monthly, every 2nd Tuesday of the month at 10:00 CE(S)T
- Notes of previous meetings at https://github.com/multixscale/meetings/wiki

---------------------------

## Next meetings

- **should we start 30min earlier to avoid overrunning?**
    - no objections
- Tue 11 March 2025 09:30 CET
    - Caspar _probably_ can't make it (traveling around this time), Kenneth will chair
- Tue 8 April 2025 09:30 CEST
- Tue 13 May 2025 09:30 CEST
- Tue 10 June 2025 09:30 CEST
- Tue 8 July 2025 09:30 CEST (without Kenneth)
    - will be rescheduled to 1 July

---------------------------

## Agenda/notes 2025-03-11

attending:

- overview of MultiXscale planning
    - https://github.com/orgs/multixscale/projects/1/views/1

- upcoming project review
    - preliminary date: Fri 12 Sept 2025 (probably final)
    - has to be in-person meeting @ Luxembourg
        - but can be minimal in-person attendance, others remote
        - focus should be on scientific aspects for MultiXscale
- amendment update
    - PO is waiting for input from other departments
- Upcoming deliverables (**M30 - June 2025**):
    - D1.4 => RIJKSUNI (Pedro)
        - See https://github.com/multixscale/planning/issues/104 for link to Overleaf project
        - first draft already their
    - D1.5 => SURF (Caspar)
        - TODO
        - https://github.com/multixscale/planning/issues/105
        - No overleaf project yet
    - D5.3 => UGent (Kenneth)
        - TODO
        - https://github.com/multixscale/planning/issues/153
        - No overleaf project yet
    - D6.3 => NIC (Neja)
        - once outline is there, we should sync up? **Has this been done?**
        - https://github.com/multixscale/planning/issues/89
        - Summary of activity is in the Overleaf project
    - keep deliverables short => ~15 pages max.
    - set early internal deadline to get these fully done: 1st week of June?
        - **(20250211) We should come up with concrete timeline that takes into account events like EuroHPC Summit, EUM'25, ISC'24 + discuss outline**
            - set outline before kickoff meeting
            - kickoff meeting **soon**
                - include Alan + Thomas too, next to 3 people above
                - next couple of weeks, before next WP1+WP5 sync meeting
                - last week of Feb
            - then regular follow-up meetings (bi-weekly)
        - **Maybe a short meeting with the ~~4~~ 6 horsemen mentioned above?**
            - concrete proposals:
                - Mon 7 April 2025 14:00-15:00 CEST
                - joining: Kenneth/Lara (UGent), Caspar/Maxim/Satish (SURF), Thomas/Richard (UiB), Pedro/Bob (RUG), Alan (UB)
    - D1.4 Support for emerging system architectures (RIJKSUNI)
        - Arm CPUs: in place for `aarch64/{generic,neoverse_n1,neoverse_v1}`
        - A64FX (Deucalion): ~30% done
        - NVIDIA Grace (JUPITER)
        - Sapphire Rapids (Leonardo + MareNostrum5)
        - AMD GPUs / ROCm: to start
        - Zen4 (AMD Genoa): on par with other CPU targets
        - Zen5 (AMD Turin): to start
        - D1.4 should also also cover RISC-V (despite that having a separate task)
    - D1.5 Portable test suite for shared software stack (UGent - actual: SURF)
        - Mixin class, easier portability
    - D5.3 Report on testing provided software (SURF - actual: UGent)
        - Not just test suite, but also test suites run during build of software
        - Can say something on the need for GPU build infra so that we can run GPU unit tests
        - Integration with Ramble
        - EESSI testsuite Dashboard
        - **(20250211) Kenneth + Caspar will team up to get organised on D1.5 + D5.3**
    - D6.3 Interim report on Community outreach, education and Training (NIC)
        - assigned to Neja, to start?
        - should ask Susana/Alan for help?
        - should take into account contents D7.2 (already delivered)
        - **review report mentions not enough outreach to general public**
            - mostly focused on scientific aspect of MultiXscale?
            - 11 Feb 2025: International Day for Womans + Girls in Science
                - any MultiXscale partners doing activities for this?
            - 8 March 2025: International Women's Day
                - featuring Women working for MultiXscale
                - Lara + Celine were selected for SC'24 women's profiles
            - interview with Matej to explain why work done in MultiXscale is relevant to society
                - maybe involve other people?
            - press release was prepared for MultiXscale General Assembly
                - wasn't really picked up
            - (Alan) we should poke CASTIEL2 on this, ask them for help
            - EuroHPC podcast interview (Lara + Kenneth with NCC Belgium)
                - recording scheduled for 7 March 2025
                - improve balance between EESSI/scientific work
                - pull in Tilen remotely?
            - short YouTube videos explaining what MultiXscale does?


- WP status updates
    - [SURF] WP1 Developing a Central Platform for Scientific Software on Emerging Exascale Technologies
        - [UGent] T1.1 Stable (EESSI) - due M12+M24
        - [RUG] T1.2 Extending support (starts M9, due M30)
            - Sapphire Rapids + Zen4 are on par \o/
            - AMD ROCm WIP (Bob)
                - ROCm itself should be ready by M30
                - TODO:
                    - software on top: LAMMPS
                    - exposing AMD GPU drivers
        - [SURF] T1.3 Test suite - due M12+M24
            - mixin class
            - several PRs minor fixes/enhancements
            - extra configuration file to run test suite in job test step
                - can be tricky for example due to site-specific job environment aspects
                - Caspar will give a talk on EESSI test suite at EUM'25 (https://easybuild.io/eum25/#program)
            - TODO:
                - tests for more software
                - gap in docs
        - [BSC] T1.4 RISC-V (starts M13)
            - need to look back at what was promised in Grant Agreement, make sure we don't miss any milestones
            - LLVM support in EasyBuild v5.0 will improve *a lot*
                - which LLVM version is BSC working with for RISC-V compiler toolchain
                - are the patches open source?
            - start ramping up the effort, look into advantages with LLVM-based toolchain
            - EasyBuild is starting to work towards adopting an LLVM-based toolchain
        - [SURF] T1.5 Consolidation (starts M25)
            - ongoing discussion on changes to the bot to avoid security problems
            - tweaks to the bot to make it easier to leverage for testing contributions to EasyBuild
            - we should try to streamline the process to software into EESSI if easyconfigs were contributed to EasyBuild
            - start with testing on top of EESSI (on Arm), but not make that a "primary target" to get contributions merged into EasyBuild
                - see also https://github.com/easybuilders/easybuild/wiki/Notes-from-EasyBuild-maintainer-summit-2025#testing-setup
                - and talk by Sebastian on Test Infrastructure for EasyBuild at EUM'25
    - [UGent] WP5 Building, Supporting and Maintaining a Central Shared Stack of Optimized Scientific Software Installations
        - [UGent] T5.1 Support portal - due M12
        - [SURF] T5.2 Monitoring/testing (starts M9)
            - ~10 systems now in dashboard @ https://eessidashboard.eessidashboard.src.surf-hosted.nl
                - now also via HTTPS
                - We can set up an alias for this: https://dashboard.eessi.io (via Alan)
            - no confirmation yet from IT4I whether we can expose performance data from Karolina
            - prepare document to request approval from sites to publish data publicly
        - [UiB] T5.3 community contributions (bot) - due M12
        - [UGent] T5.4 support/maintenance (starts M13)
            - weekly rotation still going well
            - more issues being opened by people outside of MultiXscale/EESSI
    - [UB] WP6 Community outreach, education, and training
        - proposals to organise training sessions related to EESSI
            - relatively short: max. 2h
            - when?
                - 4 weeks in a row in May(-June)?
            - focus on talk + live demos
                - let people request access to "demo" cluster for experimenting with EESSI
            - topics:
                - [Kenneth] CernVM-FS
                - [Thomas] general intro to EESSI
                - [Alan] short session on CI/CD with EESSI (GitHub Actions, GitLab runners)
                - [Bob] building software on top of EESSI + local software stack on top of EESSI
            - promote this via CASTIEL2?
        - EESSI-related talk @ HPCKP'25?
            - could fit into industry training
            - Eli will check what the options are at HPCKP
        - VSC (Austria) considering to switch to EESSI
            - help them, open support issue, eventually blog post?
    - [HPCNow] WP7 Dissemination, Exploitation & Communication
        - EuroHPC Summit
            - poster => when is MultiXscale poster presented?
            - Guilia will attend CASTIEL2 industry workshop on Monday
            - EESSI will be featured in "The Concept of Federation in its Various Aspects" session on Thu afternoon
            - also attending: Eli, Kenneth, Lara
        - ISC'25
            - proposals for tutorial/BoF on EESSI were not accepted :(
            - Eli & Helena will be able to present in POP3 workshop
            - talk @ EuroHPC booth: can be handled by Do IT Now
            - maybe also talk at Azure (or AWS) booth
            - raffle with RPi starter kit
        - GOOD conference (Open OnDemand)
            - March 17-21, see https://openondemand.org/good
            - booth from Do IT Now
            - talk on connecting EESSI with Open OnDemand
                - also blog post on this?
        - International Womens Day campaign
            - see https://www.multixscale.eu/2025/03/07/women-at-multixscale-coe-international-womens-day-2025 + LinkedIn
        - press release on EESSI award
            - draft sent to EuroHPC JU
            - also cover EuroHPC User Day publication


### Other topics

- 


---------------------------

## Notes of previous meetings

see https://github.com/multixscale/meetings/wiki
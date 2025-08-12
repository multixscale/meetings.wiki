# MultiXscale WP1+WP5 sync meetings 

- Monthly, every 2nd Tuesday of the month at 09:30 CE(S)T
- Notes of previous meetings at https://github.com/multixscale/meetings/wiki

---------------------------

## Next meetings

- Tue 9 September 2025 09:30 CEST
    - 3 days before review

---------------------------

## Agenda/notes 2025-08-12

attending:
- Caspar
- Kenneth
- Petra
- Thomas
- Susana
- Giulia
- Helena
- Lara
- Pedro

### General

- Review preparation
    - Financial information still needed from some partners (UiB)
        - also some justifications needed for deviations
            - required for BSC + UGroningen (for deviations "Other financial goods & services")
        - Thomas: Are our documents in yet, e.g. financial statements?
            - Petra: not yet.
            - Thomas: ok, if you reach out again, please put me and Richard in CC
    - periodic review puzzled together by Petra
        - will be uploaded for review this Thursday
        - several small questions that Petra had were answered during the call
        - Caspar/Kenneth will provide updated numbers to Petra on # systems where EESSI is available + # software available in EESSI

- Gathering input for another amendment
    - This will be discussed with the EU project officer to see if they find it necessary to write another amendment

- Review
    - Each task needs to provide 1, at most 2 slides
    - 30 mins for WP1, 30 mins for WP5
        - Mostly: 1-2 slides per task. Maybe some general overview / objectives.
        - Kenneth and Caspar will prepare the slides, where needed ask input from task leads
            - Kenneth and Caspar will organize a joint meeting to kick it off
            - We will combine  WP1 & WP5 in one slide deck.
            - We will try with the small tags indicating the tasks and deliverables the slide relate to
    - One prep session 28th of August, a second one early 

- Working on redesign of the website

- Success stories from Thomas: got a new grace-based system with slingshot interconnect. While this is not trivial to support for EESSI out of the box, they did manage to get it working through the customization capabilities of host-injections

- CUDA GPU support: we are progressing nicely and things are converging
    - Alan has an open PR with CI tests that will test if all GPU software is the same accross all supported architectures
        - That currently fails, because it is _not_ the same yet (CUDA, cuDNN, GROMACS, LAMMPS, ESPResSo, some others are still failing)
    - Caspar has an open PR to rebuild CUDA / cuDNN. This will also redirect the symlinks to prefixes that are _not_ CPU micro-arch specific (i.e. prefix will be `.../x86_64` instead of `.../x86_64/amd/zen4`)
        - 39 tarballs (all CPU+GPU archs that are supported)
    - Thomas has an open PR to bundle tarballs in single staging PR
        - Reviewed by Caspar and Bob
        - Bob put it in production, since the GPU builds are hard to handle otherwise
    - Lara has an open PR to the bot to support allocating the different node types at UGent
        - Reviewed by Kenneth, Thomas, Caspar
    - Once all of these are merged, we can (probably) say we fully support CUDA GPUs

- EESSI 2025.06
    - Update for EESSI-extend, but couldn't deploy because of Deucalion being down
        - Should be possible now
- Open PR for docs reflecting the split between `software-layer` and `software-layer-scripts` https://github.com/EESSI/docs/pull/501
    - Could use a re-review (@Caspar)

- CI/CD hackathon
    - Some registrations, but not so many

- Had a rehearsal for the happy hour
    - No registrations, just drop in

### WP status updates

- Skipped, focussed on the periodic report
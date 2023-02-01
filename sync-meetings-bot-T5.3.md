live notes during meeting: https://hackmd.io/z6hu9gkoR6G1yCichemorA

Snapshot of meeting notes is included below, cut-and-paste from HackMD note

***

# MXS - T5.3 Facilitating community contributions to the central software stack

See end of document for [task admin info](#task-admin-info)

--------------------------------------------------------------------------------------------------------

# meeting notes

## Tue 14 Feb 2023 (09:00 CET)

- goals
    - [Thomas]
        - finish bot/build.sh work, install version on Saga, Fram and eX3/Fox
        - determine good first issue for Jonas
        - try compat-layer PR #163
    - [Kenneth]
        - figure out why OpenFOAM build doesn't work (software-layer PR #195)
        - easily retrigger individual builds from PR
            - see also Thomas' PR #85
        - work with Thomas to get his PRs merged
            - bot
                - (upcoming PR, see https://github.com/EESSI/eessi-bot-software-layer/compare/main...trz42:eessi-bot-software-layer:enhancement/bot-build-with-swl-pr216)
            - software-layer
                - https://github.com/EESSI/software-layer/pull/215
                    - => sync call at Wed 1 Feb at 13:30 CET
                - https://github.com/EESSI/software-layer/pull/216
                - (upcoming PR, see https://github.com/trz42/software-layer/tree/enhancement/bot-build-with-swl-216)
                - https://github.com/EESSI/eessi-bot-software-layer/pull/85
    - [Bob]
        - test compat-layer PR #163 with bot using bot:build label

--------------------------------------------------------------------------------------------------------

## Tue 31 Jan 2023 (09:00 CET)

- agenda
    - status (see below)
    - overall progress ... how to move on? ... how to avoid that PRs wait too long before getting reviewed (also: how to avoid diverging development branches)?
        - maybe we need a bit more (realistic) goals?
- status
    - PRs merged
        - #136 (try and except in pr_comments) including several unit tests using _fixtures_ and _mocking_ --> opened issue [#145](https://github.com/EESSI/eessi-bot-software-layer/issues/145) to revisit tests and improve the code quality
            - cleaning up tests is WIP by Kenneth, needs more work (but not urgent)
        - #144 (run bot/build.sh script in build job script, if it exists)
            - Kenneth started creating bot/build.sh script for software-layer, very WIP still...
        - software-layer #210 (R 4.1.0) - all installs (except ppc64le) built with bot
    - PRs open
        - #127 (providing an overview of a PR's status ...)
        - #85 (tool to resubmit a build job locally)
        - software-layer #195 (OpenFOAM v9)
            - first attempt to let bot build it failed (consistently?)
            - looks like a problem with a dependency?
        - compat layer: https://github.com/EESSI/compatibility-layer/pull/163
            - incl. bot/build.sh script
    - issues closed
        - none
    - issues opened
        - #146 (submit build jobs with default time limit, add configuration option to use different time limit)
        - #145 (improve code quality of unit tests)
    - work in progress
        - [Thomas] major rework of jobscript submitted by bot and the interface between the job and the "payload"
            - based on discussion on 19 Jan
            - bot repo:
                - https://github.com/trz42/eessi-bot-software-layer/tree/enhancement/bot-build-with-swl-pr216
            - swl repo:
                - https://github.com/trz42/software-layer/tree/enhancement/bot-build-with-swl-216
                - example PR to be built using the above branch https://github.com/trz42/software-layer/tree/add-CaDiCaL-1.3.0-GCC-9.3.0-NESSI
            - added a little feature preview where one could enable/disable build targets in a pull request, see https://github.com/NorESSI/software-layer/pull/1#issuecomment-1407726812
            - for passing down environment variable into compat layer env, see https://github.com/EESSI/software-layer/pull/220/files
    - [Jonas] got bot running on Saga
    - other
        - setting up GH project (NorESSI) and bot instances for NESSI to let project members use the bot for building software stack
            - should cover `x86_64/generic`, `x86_64/amd/zen2`, `x86_64/intel/broadwell`, `x86_64/intel/skylake_avx512` and `86_64/intel/cascadelake`
            - idea is to _eventually_ use HEAD version of EESSI/software-layer and move all repository specific config/settings out of the software-layer repo to the configuration of a bot instance (e.g., a bot instance could build for EESSI or NESSI using the exact same PR)
    - discussion
        - need a way to remove files/directories before building (to trigger rebuild) and also for the ingestions to remove from files from cvmfs repository see issue #147

- planned goals
    - [Thomas]
        - Hafsa's open PRs (#136): finish & merge
            - TODO revisit all C* cases (testing `update_comment`)
        - code & doc cleanup
        - resubmit PR (#85)
            - mark as draft for now (don't expect others to review)
            - try to let Bob review it so he gets introduced to parts of the code
        - resume work on #127 (PR status overview)
        - try [EESSI/software-layer #216](https://github.com/EESSI/software-layer/pull/216) with bot (addressing issues [#135](https://github.com/EESSI/eessi-bot-software-layer/issues/135), [#98](https://github.com/EESSI/eessi-bot-software-layer/issues/98), [#88](https://github.com/EESSI/eessi-bot-software-layer/issues/88), [#42](https://github.com/EESSI/eessi-bot-software-layer/issues/42))
    - [Kenneth]
        - implement end-to-end test
            - should get PR #136 merged first since that includes lots of tests with mocking
        - migrate docs in README to mkdocs website
            - incl. adding high-level bot overview to docs
    - [Bob]
        - set up current bot and play with it
            - app.cfg.example should be cleaned up, has some duplicate sections
            - maybe try bot for new compat layer build script
    - [Jonas]
        - try bot

--------------------------------------------------------------------------------------------------------

## Thu 19 Jan 2023 (10:30 CET) - make bot job script use bot/build.sh from repo

- present: Bob, Kenneth, Thomas
- reason
    - can be used for software layer, compat layer, automating build of cluster-specific software stack, ...
    - maybe also for testing EB easyconfig PRs?
- status w.r.t hardcoded stuff in current bot implementation
    - bot side: scripts/eessi-bot-build.slurm
    - software-layer: install_software_layer.sh, EESSI-pilot-install-software.sh, run_in_compat_layer.sh
        - `./build_container.sh run /tmp/$USER/EESSI $PWD/install_software_layer.sh`
    - how to check whether build work is now hardcoded in job manager
        - see "EESSIBotSoftwareLayerJobManager.process_finished_job"
        - maybe job manager should call a bot-check-build.sh script?
        - or bot-build.sh script should touch a SUCCESS/FAIL file?
- use bot/build.sh script
    - we'll eventually also have other scripts that the bot should use, like test/deploy/create_tarball/...
- stuff to communicate from bot to bot/build.sh script
    - via a JSON file that bot/build.sh script can pick up?
    - fields
        - $CPU_TARGET
        - HTTP proxy to use (if any)
        - for which repo software should be built
            - EESSI, NESSI, test/develop repo, ...
        - for which (EESSI) version software should be built
        - `cvmfs_customizations`
        - tmpdir to use?
- what should bot still do?
    - prepare working directory for job
    - run some checks (in job script)
        - verify CPU target (since we bypass archspec)
            - to verify whether bot is correctly configured
            - requires latest archspec (or archdetect, or both)
- steps
    - [KH] update eessi-bot-build.slurm job script to run bot/build.sh if it's there
        - fall back to what it does now if not
    - make different bot/build.sh scripts
        - [KH] for current EESSI pilot (software-layer)
        - [TR] for PR#216 (eessi_container.sh), Thomas tries this on local system
        - [BD] Bob has already some script for using bot @ RUG
        - [BD] Bob has one for the compat layer
        - [KH] bot/build.sh for VSC/UGent + for testing easyconfig PRs
- other wild ideas
    - bot:build label could be made more fine-grained
    - examples:
        - bot:build:nessi
        - bot:build:eessi:aarch64/graviton2
            - or maybe better via comment that give specific instructions to bot?

--------------------------------------------------------------------------------------------------------

## Tue 17 Jan 2023 (09:00 CET)

- present: Bob, Kenneth, Thomas

- status
    - PRs merged
        - #131 (dedicated log)
        - #132 (retry after exception when getting GitHub token)
        - #137 (expose error when read_config fails)
        - #138 (use .diff patch file to set up build job ...)
        - #141 (let bot pass CPU target to ... build job ...)
    - PRs open
        - #136 (try and except in pr_comments)
            - using retry library, allows to use a @retry decorator for specific functions
                - see https://pypi.org/project/retry
                    - this one is not actively maintained (last update: May 2016)
                - switch to [retry2](https://pypi.org/project/retry2)?, or [pyretry](https://pypi.org/project/py-retry, or https://pypi.org/project/the-retry, ...
            - sleep mocked
            - some code cleanup done
            - TODO revisit all C* cases (testing `update_comment`)
        - #127 (providing an overview of a PR's status ...)
        - #85 (tool to resubmit a build job locally)
    - issues closed
        - #140 (bot build script should make sure correct CPU target is used)
        - #125 (dedicated log method in event handler + job manager)
    - issues opened
        - #139 (find alternative for retry package)
        - #142 (job manager crash due to "Bad credentials")
            - may be fixed by retry in PR #136
    - practical problems hit when build R 4.1.0 with bot
        - crashing job manager
            - see issue #142, should be fixed by PR #136
        - crashing installation due to fluke (GitHub --from-pr trouble)
            - would be nice to be able to instruct bot to retry for a specific CPU target
        - overview of current status across all CPU targets is difficult => see ongoing work on letting bot create overview in PR description (issue #93 + PR #127)
    - other (see goals below + any other work related to bot)
        - related work on EESSI/software-layer
            - merged PR #220 (update script to take into account `$EESSI_SOFTWARE_SUBDIR_OVERRIDE` ...)
            - merged PR #218 (... script for checking on missing installations ...)
        - lots of work towards more (unit) testing, reading up on mocking, fixtures, etc.
        - Jonas: intro to GH apps, setting up demo GH app, intro to HPC, setting up bot
        - making bot "agnostic" of EESSI
            - let build job script call a "bot-build.sh" script available in the repository
            - will help both for using bot to manage own install stack, but also for letting bot build compat layer

- discussion
    - adopt strategy to have test implemented before change?
    - analyse result of build job
        - number of ec built
        - number of files in tarball
    - retry in build script
    - bot could retry to build for a target
    - general overview of what is being built by all bot instances
    - tune number of cpu cores used, amount of memory/disk space needed
        - what components need to be updated, only bot, only eb, both ...
        - collect information about resource usage of bot jobs
    - define interface between bot and "software-layer" or "compat-layer" or ...
        - bot-build.sh in target repo

- goals
    - [Thomas]
        - Hafsa's open PRs (#131, #132, #136): finish & merge
        - code & doc cleanup
        - resubmit PR (#85)
            - mark as draft for now (don't expect others to review)
            - try to let Bob review it so he gets introduced to parts of the code
    - [Kenneth]
        - implement end-to-end test
            - should get PR #136 merged first since that includes lots of tests with mocking
        - migrate docs in README to mkdocs website
            - incl. adding high-level bot overview to docs
    - [Bob]
        - set up current bot and play with it
            - app.cfg.example should be cleaned up, has some duplicate sections
    - [Jonas]
        - intro to bot
- building new compat layer
    - one script to build compat layer in container with Ansible playbook
    - Ansible playbooks don't require root permission anymore, they just assume that /cvmfs is writable


--------------------------------------------------------------------------------------------------------

## task kickoff meeting (Thu 5 Jan 2023)

- present: Bob, Kenneth, Thomas

- status bot
    - working prototype
        - running bot instances get notified of GitHub events
        - bot submits build jobs when bot:build label is added
        - bot runs upload script to S3 bucket when bot:deploy label is added
        - example: https://github.com/trz42/software-layer/pull/46
        - maybe script to ingest tarballs should be integrated with the bot?
    - issues https://github.com/EESSI/eessi-bot-software-layer/issues
    - open PRs https://github.com/EESSI/eessi-bot-software-layer/pulls
    - actually using current prototype helps a lot to identify things that can be improved
        - ~1000 jobs launched by bot in scope of NESSI project (6 bot instances)
- first steps (not fully ordered)
    - finish open PRs -- [Thomas]
        - except [#129 "pull request overview"](https://github.com/EESSI/eessi-bot-software-layer/pull/127)
    - end-to-end test (code coverage) -- [Kenneth takes another look]
    - code+doc cleanup sprint -- [Thomas has a look in parallel]
        - docstring
        - string formatting
        - code consistency
        - README -> mkdocs conversion => out of scope for this sprint
    - agree on development practices
        - 2-pairs of eyes rule: never merge your own PR
        - keep docs up-to-date along with changes being made
        - code style: honor the Hound CI
        - keep PRs smallish - relatively easy to review
        - aim for short lifetime of PRs - get them reviewed/merged quickly
        - make sure that changes being made are covered by the tests
            - once we have an end-to-end test
            - do add unit tests for new/tweaked functions
    - prepare a first release 0.1.0
        - label issues accordingly
        - should include docs (mkdocs)
        - package and publish on PyPI?
        - most bot instances should be only running released version
        - one bot running "develop" to have live testing of recent changes
    - document how to set up/use bot for different environments: production, development, testing
        - purpose
        - scope (EESSI, MXS, personal)
        - setting them up
        - maintaining / operating them
    - agree on roadmap for bot
        - what should be done by v0.1.0
            - features that make our life easier
            - end-to-end test
        - also for next releases
            - what makes life of other people easier
        - which features should be implemented by end of 2023 (MXS milestone)
- midterm goals
    - policy for community contributions
        - LICENSE clear (automatically checkable/verifiable?)
        - easyconfig available -- builds on generic target (maybe guidelines for testing this with eessi_container?)
        - "compatible" with current EESSI version
            - not too many missing installations per PR
        - (ReFrame tests available)
        - (documentation available)
        - same for all dependencies
    - build software for next EESSI pilot version via bot
        - do this ourselves to check that bot is working well
    - get others "use" the bot via community contributions (PRs to EESSI/software-layer)
        - set up hackathon to get people to open PRs that bot acts on
- long term goals
    - make bot usable for EESSI (and beyond)
    - let bot build entire software stacks quickly and using resources carefully
        - building in parallel, splitting up builds across multiple jobs (via EB)?
    - document bot in a (research) paper
        - maybe for JOSS (Journal of Open Source Software - https://joss.theoj.org)
        - or talk/presentation (automation or HPC devroom at FOSDEM?)
- next meeting(s)
    - every two weeks
    - not on Mon/Fri (Thomas), not Wed (Bob)
    - Tue 17 Jan'23 - 09:00 CET
    - Tue 31 Jan'23 - 09:00 CET
    - Tue 14 Feb'23 - 09:00 CET
- internal milestones (for organising work) -- maybe rather think in releases
    - production & development environment described/set up
    - mapping involved components and their interfaces
        - documentation => to be written by Thomas/Kenneth, reviewed by Bob?
- dependencies
    - access to (HPC systems) (Slurm) resources for running bot instances
        - should cover all CPU (later also GPU) targets used in EESSI
        - running bot instances with personal accounts or robot accounts or build mostly on AWS/Azure
        - also depending who can set the labels
    - (new) compatibility layer
    - (new) Stratum 0 - dedicated server at RUG + under eessi.io domain


# task admin info

## milestones
- none

## deliverables

- D5.1 Community contribution policy and GitHub App
- due: M12
- partners: __Uib__ (6PM), Ugent (2PM), RIJKSUNIGRON (2PM)
- People involved:
  - Bob (RIJKSUNIGRON)
  - Kenneth (Ugent)
  - Jonas, Thomas (Uib)
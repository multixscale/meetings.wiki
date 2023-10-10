# EESSI support sync meetings

see also https://gitlab.com/eessi/support/-/wikis/Support-rotation (this page is not public)

## 10 Oct 2023 11:00 CEST (sync meeting)

Attendees: Alan, Kenneth, Lara, Pedro, Bob, Caspar
Excused: Thomas

### Open tickets

#### New tickets

- no new tickets 

#### Follow up open tickets

- No open tickets

### Closed tickets

- [issue #1: add support to EESSI documentation](https://gitlab.com/eessi/support/-/issues/1)
    - see https://www.eessi.io/docs/support
- [issue #2: update response templates](https://gitlab.com/eessi/support/-/issues/2)
- [issue #3: update labels](https://gitlab.com/eessi/support/-/issues/3)
- [issue #6: set up rotation](https://gitlab.com/eessi/support/-/issues/6)
    - test rotation Oct-Dec 2023
- [issue #7 & 8: test support@eessi.io](https://gitlab.com/eessi/support/-/issues/7)

## Recent support requests

- problem with installing Pillow => open issue in support portal?
- Espresso
    - make sure CMake uses correct Python => should be fixed in CMakeMake easyblock?
- TensorFlow
    - *missing*.yml + generating fake module files
- walBerla
    - see Xin's easyconfig PR (WIP Maxim + Xin)
- LAMMPS

## Tasks

- document how to build stuff on top of what's provided in EESSI
    - with/without EasyBuild
    - leverage `configure_easybuild` script from https://github.com/EESSI/software-layer/blob/2023.06/configure_easybuild
    - [easyblocks PR #2638](https://github.com/easybuilders/easybuild-easyblocks/pull/2638) is helpful to facilitate manual builds
- reword expected effort for on/off rotation in terms of person hours

### Planning

- Alan: Need to add acknowledgement of MXS funding to https://www.eessi.io/docs/support
    - Ask Neja for example text
    - I think it's "The MultiXscale project is funded by the European High Performance Computing Joint Undertaking (JU) and countries participating in the project under grant agreement no. 101093169"
- News item for MultiXscale on availability of EESSI support portal
- support via Slack
    - encourage people to open an issue to get answer "on record"
    - important for MultiXscale D5.4 "Overview of support requests"
        - also includes people helped in Slack, PRs to EESSI/software-layer & EasyBuild
    - mention in deliverable?
- SKA
    - encourage them to contact us through support portal
- start testing easyconfig PRs in EESSI environment
    - on both x86_64 and aarch64
    - as non-blocker test environment

### Next meeting

- Tue 17 Oct 2023 11:00 CEST (handover meeting UGent -> SURF)
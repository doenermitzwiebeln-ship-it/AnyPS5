### What

Implement SET_CONFIG_REG (opcode 0x68). It was listed as unsupported, now it writes config registers like SET_SH_REG / SET_CONTEXT_REG do. Added ConfigRegisterBase 0x2000 and handling in registerBankBase.

### Tested

Builds successfully with cmake --build build (EXIT: 0). No emulator/dumps available to run a game, needs testing by someone with a game that uses SET_CONFIG_REG.

### Checklist

- [x] Based on current `main`; no other open PR implements the same functions
- [x] One topic per PR; follow-ups go in a new PR
- [x] No comments in code except technical debt and the licence notice of code adapted from upstream (see AGENTS.md)
- [x] Unimplemented paths throw (`NotImplemented`); silent stubs are listed under Silent stubs in their library's technical debt file
- [x] No notes, investigation `.txt` files or images added to the repository (attach them to this PR)
- [x] New third-party code is a submodule built from source
- [x] Generic behaviour, not specific to one title
- [x] Depends on: none
- [x] Fixes: none
- [x] Unblocks: none
- [x] GPUs tested: n/a
- [x] AI-assisted: yes

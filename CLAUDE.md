# CLAUDE.md: OGSR-Engine-CoP-Dlssg-Pip-scopes

*Written by Claude Opus 5.6.*

OGSR engine for S.T.A.L.K.E.R. Call of Pripyat (C++/DX11), based on the upstream OGSR release [`3.616_CoP`](https://github.com/OGSR/OGSR-Engine/releases/tag/3.616_CoP), commit `e5c179865`. The goal is to bring over the picture-in-picture 3D scopes and NVIDIA DLSS Frame Generation from the Shadow of Chernobyl fork, [OGSR-Engine-Dlssg-Pip-scopes](https://github.com/MaartenVaanThomm/OGSR-Engine-Dlssg-Pip-scopes). **Neither is ported yet**: check `git log` for what this repository has already changed.

## Project facts

- Solution: `Engine.sln`; engine code in `ogsr_engine/`; the resources that OGSR ships in `Game/Resources_CoP_1.6.02/gamedata/`.
- This is a standalone copy with the full upstream history, not a GitHub fork. Upstream CoP work is on the `main_cop_cs` branch and in the `*_CoP` tags of `https://github.com/OGSR/OGSR-Engine.git`; `main` there is Shadow of Chernobyl. Merge from upstream in its own pull request.
- Both games share history: the SoC fork is based on upstream commit `034e05a79`, which is also an ancestor of `main` here. Changes can be merged or cherry-picked from the fork. Its resources are under `Game/Resources_SoC_1.0006/`, here they belong under `Game/Resources_CoP_1.6.02/`, and the two games differ in config and script layout.
- In the fork, `docs/ARCHITECTURE.md`, `docs/BRANCHES.md` and `CHANGELOG.md` describe how PiP and DLSS-G work and what has already been tried. Read them before porting.

## Building

GitHub builds the engine; nobody needs a local clone or Visual Studio. `.github/workflows/push.yml` ("Main Workflow") runs on every push to any branch and on every pull request, and uploads two artifacts:

| Artifact | Use |
|---|---|
| `OGSR_Engine_COP_EDITION_x64_3.<run>_Release.7z` | playing and testing |
| `OGSR_Engine_COP_EDITION_x64_3.<run>_ReleaseTracyProfiler.7z` | profiling with Tracy only |

- `<run>` is the workflow run number, not an engine version. The archive holds `bin_x64\` and the repository's `gamedata\`.
- Download: Actions tab, the run, Artifacts at the bottom of the Summary page (needs a GitHub login; artifacts expire). Creating a GitHub release builds the tag and attaches both archives to it permanently.
- If a change touches only C++ code, the tester needs only `bin_x64\` from the archive. If it touches `Game/`, list the changed files in the pull request: the test install has its own mods on top, and copying the whole `gamedata\` would overwrite them.
- Local build, if someone wants one: run `Update_Components.cmd`, then build `Engine.sln` as x64 Release in VS 2022.

## Rules

- `main` must always build. Every change goes through a branch and a pull request; the owner merges.
- Engine code and OGSR's own resources only. The repository is public: do not commit other people's mods, original game files, or anything whose author has not allowed publishing. License: `LICENSE.md` (non-commercial use only).
- Make the smallest change that does the job and leave unrelated code alone. Ask the owner before making a design decision that was not agreed, including shortcuts and approximations.
- Verify in the code before stating how something works. Take console command names, defaults and ranges from the source.
- A successful build is not an in-game test. State in the pull request what was checked and what the owner still has to check in the game.
- Repository docs are in English, plain and concise. Every AI-generated document has a visible byline with the exact model name.

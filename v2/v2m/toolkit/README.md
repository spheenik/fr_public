# Moved to v2redux

The oracle scaffold (`oracle.h`, `v5_oracle.c`), the demo oracle harnesses and the
depack/carve tools (`era`, `kkr_unpack.py`) now live in the v2redux repository,
under `oracle/`:

- `oracle/oracle.h`, `oracle/v5_oracle.c`
- `oracle/harness/` — c1_fr08, c1_flybye, c1_fr014, c1_fr019, c2_candytron, c3_brullwurfel
- `oracle/depack/` — `era` and its modules, `kkr_unpack.py`
- `oracle/build.sh`, `oracle/images.sh`, `oracle/SOURCES.md`, `oracle/README.md`

https://github.com/spheenik/v2redux/tree/main/oracle

Moved from this branch at 17e70ef. The remaining lab tools here (`*_solo.c`,
`c2_render.c`, `validate/c1_solo_probe.c`) include `oracle.h` from there:
build them with `-I <v2redux>/oracle`. The analysis notes (`*-extraction/NOTES.md`,
`fr08-extraction/DELTA.md`, `era-hunt-manifest.md`) stay here as history.

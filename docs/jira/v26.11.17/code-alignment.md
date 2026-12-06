# code-alignment — clap-noun-verb v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/clap-noun-verb`
- Branch at generation: fix/v26.8.8-feature-closure
- HEAD: bc8282c6c3ece93b42b6764912d7d419bbb4659b
- Tracked files: 1058
- Tracked docs markdown: 82

## Build manifests (tracked at the commit above)
- `Cargo.toml`
- `package.json`
- `Justfile`
- `ggen.toml`
- `.tool-versions`
- `CLAUDE.md`
- `AGENTS.md`
- `README.md`

## Top-level layout (tracked file counts)
- `.`: 77
- `.cargo`: 2
- `.chatmangpt`: 2
- `.claude`: 1
- `.claude-flow`: 2
- `.cursor`: 12
- `.githooks`: 7
- `.github`: 7
- `.hive-mind`: 2
- `.specify`: 1
- `archive`: 358
- `benches`: 3
- `bin`: 1
- `clap-noun-verb-any`: 55
- `clap-noun-verb-deploy`: 19
- `clap-noun-verb-macros`: 16
- `crates`: 52
- `docs`: 87
- `examples`: 129
- `fuzz`: 6
- `gates`: 1
- `ggen-templates`: 1
- `packs`: 7
- `proptest-regressions`: 1
- `queries`: 10
- `scripts`: 22
- `src`: 54
- `templates`: 15
- `tests`: 81
- `unibit-cli`: 6
- `utils`: 20
- `web`: 1

## Prior doc waves
- `docs/jira/v26.9.19`
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/clap-noun-verb
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`

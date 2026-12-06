# One Line, No Mercy: Roast Your Codebase

Entry for the [make.fun bounty "One Line, No Mercy: Roast Your Codebase"](https://make.fun/c/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2) (slug `u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2`).

## The entry

`main.py` writes one line — 128 characters, one sentence — to `/output/entry.txt`:

> This repo has 854 one-off scripts, 21 files full of TODOs, and its only test is re-running it at 3am hoping the judge is asleep.

The roast targets the very workspace that built it: the make.fun entry
workspace on this machine. The numbers are real, counted on 2026-12-07:

- **854** one-off `.py` / `.mjs` / `.sh` scripts (excluding `.venv` and downloaded kits)
- **21** of our own script files carry `TODO`s
- **0** test suites anywhere in sight

## How it works

```sh
python3 main.py   # writes /output/entry.txt (or $OUTPUT_DIR/entry.txt)
```

Deterministic: no network, no randomness, no arguments. Every run writes
the exact same bytes (verified byte-identical across repeated runs).

## Why this line

The judge compares roasts pairwise on: a specific mess a developer would
recognize, a joke that lands on first read, a real flaw that stings because
it is true, and clean phrasing in a single line under 180 characters. This
line names two countable flaws, then turns on the punchline — the only
"test" is re-running the thing at 3am and hoping the judge is asleep.

## License

MIT — see [LICENSE](LICENSE).

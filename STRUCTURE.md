# Structure

- `regulation/council/<year>/<month>-<number>/`: `regulation/council/2021/12-023/` is Regulation C/REG.23/12/21. Decisions, directives and supplementary acts follow the same pattern, under `authority/` or `council/`.
- `protocol/<year>/<month>-<number>/` for numbered protocols and `treaty/<year>-<name>/` for the others.

- In an act's folder: `preamble.md`, `art-001.md` and so on, and `annexes.md`, where the act runs in numbered articles without a gap; otherwise the whole text is `text.md`.
- `data/acts.json`: every act with its folder and days. `data/paths.json`: each act's folder. `data/laws.csv`: one row per commit. `data/pending.json`: what is left out and why.
- `tools/on.py`: reads an act on a day.
- `corpus.json`: describes the record for tools that read several Lexifina repositories.

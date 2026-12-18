# Repository guidance

- Use the [README](README.md) for the repository map and each challenge's README as the source for its constraints, required interface, input/output format, and examples. Preserve the challenge contract and keep changes scoped to the requested challenge.
- The [solution](HackerRankChallenges.sln) lists selected C# projects only. Validate a change against the affected challenge's examples and constraint-driven edge cases; the solution and CI do not cover every track or prove solution correctness.
- The checked-in [CI test include](.gitlab/test.yml) runs a shared scanning component, not challenge correctness tests.
- [30-Days-of-Code](https://git.gaulke.xyz/nick.gaulke/30-days-of-code) is a nested submodule declared in [.gitmodules](.gitmodules). Changes within it belong to that repository; avoid incidental gitlink updates.

Before working, read and follow
[Spellbook's `AGENTS.md`](https://git.gaulke.xyz/nick.gaulke/spellbook/-/blob/main/AGENTS.md)
and applicable steering files under its `.agents/` directory, following their
links as needed. Do not assume linked guidance is loaded automatically; report
any inaccessible guidance.

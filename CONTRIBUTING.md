# Adding a repo to the index

1. **Fork it into the org** (skip for external-only tracking):
   ```bash
   gh repo fork <owner>/<repo> --org Select-Technology-US --clone=false
   ```
2. **Pick a category** from the README. Only add a new `###` category when at least two repos belong in it.
3. **Add one line** to `README.md` under that category, using this exact pattern:
   ```markdown
   *   [emoji Name](https://github.com/Select-Technology-US/<repo>) <sub>↗ [owner/repo](https://github.com/owner/repo)</sub> - One-line, benefit-focused description. `Language` `License`
   ```
   For tracked-but-not-forked projects, link to upstream and use `<sub>↗ external</sub>`.
4. **Add the matching entry** to `repos.yaml` (`status: fork` or `status: external`).
5. Update the counters in the README header if the totals changed.
6. Open a PR titled `index: add <repo>`.

## Style
- Descriptions: one line, no marketing fluff, no star counts (they go stale).
- Keep entries within a category roughly ordered by relevance to our stack.

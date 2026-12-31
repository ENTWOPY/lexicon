# Working on the web lexicon

## Find the entry

- The site is a standalone [HTML file](index.html). Search for an exact study ID at the start of a catalog row, such as `liquid-glass|`. Read the nearby parser and the affected example before editing. Avoid reformatting the whole file.
- Preserve stable study IDs and existing links. A study uses a fragment such as `#liquid-glass`. A vocabulary link uses `#word/<slug>` and resolves to its associated study. Check both when renaming a term.
- Keep each definition, example direction and illustration consistent. When adding a reference, include a source and a cue for what to observe. A design example does not imply approval to adopt it in another project.

## Verify the change

- For content or behavior changes, open the page offline. Search for the term and an alias if available, follow the result, reload its direct link and navigate back. Check the affected example at narrow and wide widths.
- Preserve the embedded JSON in `script#offlineTerms`. The [Pages workflow](.github/workflows/pages.yml) checks for that element and publishes only `index.html`. Keep required content in the file.
- Hand off the changed IDs, a reproducible link, the expected and observed result, and any untested browser or input method. For guidance-only edits, check the changed instructions and their references.

# Changelog

## 1.1.0

Brought the skill in line with the Anthropic plugin directory rules. The audit method is unchanged.

- Added a plugin manifest at `.claude-plugin/plugin.json`, and an icon.
- New directory edition. It maps `SKILL.md` and `references/` into `skills/accessibility-audit/`, and adds three commands with front matter. Commands pre-approve reading tools only.
- The React reference names the packages to add to a project instead of giving install commands.
- Licence metadata now says CC0-1.0 everywhere. The package file, the source manifest and the README still said MIT.
- README gained a Data and privacy section.
- The `tsx` dev dependency moved from 4.7.0 to ^4.21.0.
- New: a build and gate for the directory edition, a check on every pull request, and a publish workflow for a `directory` branch.
- Line endings are set to LF.

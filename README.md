# Kaiju Site Skills

The skills every [Kaiju](https://github.com/SplittingAtom/kaiju) install starts with, and the place
where they are edited. A Kaiju release includes a copy of this repository at a fixed commit, so an
install without internet access has all of them.

## The skills

| Skill | What it does |
| --- | --- |
| `agent-creator` | Interviews you and drafts, tests and improves a Kaiju agent |
| `charts` | Bar, line, scatter and histogram charts from CSV or Excel data |
| `code-review` | Checks files or a git diff for risky patterns, secrets and style |
| `data-analysis` | Profiles and queries CSV, Excel and Parquet data |
| `docx` | Creates and reads Word documents |
| `kaiju-guide` | Answers questions about using and administering Kaiju |
| `pdf` | Creates, reads, searches, splits and merges PDFs |
| `skill-creator` | Interviews you and drafts, tests and improves a Kaiju skill |
| `xlsx` | Creates and reads Excel workbooks |

## Layout

```
skills/<name>/SKILL.md            instructions for the agent, with a name and description on top
skills/<name>/kaiju.skill.yaml    name, version, summary, license and changelog
skills/<name>/...                 optional scripts, references and other files
```

The directory, the `name` in `SKILL.md` and the `name` in `kaiju.skill.yaml` are the same. The
format is described in Kaiju's
[skill package document](https://github.com/SplittingAtom/kaiju/blob/main/docs/skill-package.md).

## Changing a skill

1. Fork the repository and make the change on a branch.
2. **Raise `version`** in the skill's `kaiju.skill.yaml` and say what changed in `changelog`. Installs
   refuse changed files under a version they already have. Use a patch or minor version for a
   change that keeps the skill working the same way. Use a new major version for one that does not,
   because installs then wait for an admin.
3. Open a pull request. It is checked with Kaiju's own rules: every skill must be a valid package, pass
   Kaiju's scanner, and have a higher version when its files changed.

To add a skill, add a directory with `SKILL.md` and `kaiju.skill.yaml`, starting at version `1.0.0`.
It becomes a default skill on every install that updates, so open an issue first.

Skills run on other people's data. Keep scripts small and readable, work offline where you can, and
never include credentials or anything copied from a private system.

## License

Apache-2.0, see [LICENSE](LICENSE). Contributions are accepted under the same license.

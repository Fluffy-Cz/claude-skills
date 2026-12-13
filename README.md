# claude-skills

A Claude Code plugin marketplace.

## Plugins

| Plugin | What it does |
|---|---|
| `defensible-code` | A slow, collaborative build of minimal object-oriented code that the user can understand, present and defend: variants to choose from, a decision register, user-owned invariants, production tests that each name a bug, and plain-language docs. |

## Install

In a Claude Code session:

```
/plugin marketplace add <owner>/claude-skills
/plugin install defensible-code@claude-skills
```

Or from the shell:

```
claude plugin marketplace add <owner>/claude-skills
claude plugin install defensible-code@claude-skills
```

Replace `<owner>` with the GitHub account that hosts this repository.

## Use

The skill runs only when you invoke it:

```
/defensible-code:defensible-code
```

## Layout

```
.claude-plugin/marketplace.json            the marketplace and its plugins
plugins/defensible-code/
  .claude-plugin/plugin.json               the plugin manifest
  skills/defensible-code/SKILL.md          the skill: steps and cadence
  skills/defensible-code/references/       decision register, failure patterns,
                                           probing, style, tests
```

## Check

```
claude plugin validate .
```

## License

MIT, see [LICENSE](LICENSE).

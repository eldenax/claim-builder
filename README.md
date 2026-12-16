# Claim builder

A Claude Code plugin for academic writing, built for philosophy and the
humanities. It has three skills:

| Skill | What it does |
|---|---|
| `build-argument` | Turns a loose claim into a precise thesis with numbered premises, a conclusion, the strongest objections and possible replies. |
| `state-contribution` | Finds what a manuscript actually contributes and writes it as a one-sentence claim, an introduction paragraph and an abstract version. |
| `map-claims-to-sources` | Goes through a text claim by claim, shows which claims are covered by a source, and flags those that need one. |

The skills never invent references. Where a source is needed and not given,
they write `[SOURCE NEEDED]`; where something cannot be confirmed, `[CHECK]`.

## Install

```
/plugin marketplace add eldenax/eldenax-claude-plugins
/plugin install claim-builder@eldenax
```

## Use

Ask in your own words, for example:

- "Build an argument for the claim that ..."
- "What is the contribution of this paper?" (attach or paste the manuscript)
- "Check which claims in this section lack a source."

Claude replies in the language you write in.

## License

MIT

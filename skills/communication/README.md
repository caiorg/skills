# Communication skills

| Skill | Description |
|---|---|
| [`xaveco`](xaveco/SKILL.md) | Multilingual romantic conversation assistance, contextual flirting, and natural replies that preserve the user's voice. |

## Install Xaveco

Copy the entire skill directory, including its references, into the discovery directory of your preferred client. From a clone of this repository:

```bash
mkdir -p ~/.codex/skills
cp -R skills/communication/xaveco ~/.codex/skills/

# Claude Code, if used:
mkdir -p ~/.claude/skills
cp -R skills/communication/xaveco ~/.claude/skills/
```

Inspect any existing installation before copying. Restart the session and invoke the skill by name (for example, `$xaveco` in Codex or `/xaveco` in Claude Code). See the client's skill documentation for other discovery paths.

## Usage

Provide the conversation or relevant context and describe what you want to accomplish. For example:

- "Xaveco, what should I reply?"
- "Xaveco, revise this message without changing my voice."
- "Xaveco, suggest a reply in British English and explain it in Portuguese."

The skill distinguishes the language of the advice from the language of the message. It adapts to the user's register, regional variety and conversation context. It supports quick replies, analysis, options, review, strategy and simulation.

## Optional dependency

[Unslop](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md), by Poteto, is an optional editorial reference. Xaveco uses it when installed and invocation is permitted by the client; otherwise a built-in multilingual naturalness review is mandatory. No external scripts or services are required.

## References and validation

- [Knowledge base](xaveco/references/knowledge.md): research, practical frameworks and limitations.
- [Examples](xaveco/references/examples.md): illustrative scenarios and regression cases, not canned replies.

The regression cases are documented, not a claim of automated or real-world behavioral testing.

## Version history

- **1.1.0** — Multilingual adaptation, independent language selection, regional register and multilingual Unslop fallback.
- **1.0.0** — Initial conversational analysis, reply generation, calibration and naturalness review.

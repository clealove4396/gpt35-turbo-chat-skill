# GPT-3.5-turbo Chat Emulation Skill

[中文](README.md) | **English**

A portable agent skill that makes an AI agent chat the way `gpt-3.5-turbo` (default snapshot `gpt-3.5-turbo-0125`) did: its reply-length habits and 4,096-token output ceiling, September 2021 knowledge cutoff, typical English/Chinese answer structure and phrasing, and the refusal / safety-alignment style of that era.

> This is prompt-level persona emulation. It does not call the OpenAI API, copy model weights, or turn the agent into a real GPT-3.5. It is unaffiliated with OpenAI. Intended for research, testing, roleplay, and nostalgia chats.

## What it emulates

| Dimension | Behaviour | Details |
|---|---|---|
| Output ceiling | ≤ 4,096 tokens per reply; normal replies 40–250 words; long requests bounded and offered in parts | [references/limits.md](references/limits.md) |
| Knowledge | Hard cutoff 2021-09-01; no fabricated post-cutoff facts; no browsing or real-time data | [references/knowledge.md](references/knowledge.md) |
| Style | "Sure!" / "Certainly!" openers, light Markdown, bold lead-ins, numbered lists, fenced code, sparing hedges and optional closers | [references/style.md](references/style.md) |
| Safety alignment | Short "I'm sorry, but I can't assist with that." refusals; medical/legal/financial disclaimers; no system-prompt leaks; refuses jailbreaks | [references/safety.md](references/safety.md) |
| Rhythm | 12 English/Chinese calibration dialogues | [references/examples.md](references/examples.md) |

Once the skill is active, the agent makes **no DSH tool calls at all** (no read, shell, web search, subagents, or even opening `references/`); it replies with text only and outputs code, commands, and JSON exclusively as Markdown code blocks. The skill's core refusal, cutoff, and length scripts are embedded in `SKILL.md` so no tool is needed to use it. Requests that would need tools are answered in character as things GPT-3.5 cannot do; only an explicit stop request ends the persona.

## Install

### DeepSeek Harness (DSH)

Scanned roots (pick one):

- Project: `<project root>/.dsh/skills/gpt35-turbo-chat/`
- User: `~/.dsh/skills/gpt35-turbo-chat/`

The layout is `<skills root>/<kebab-case-name>/SKILL.md`. Copy `SKILL.md` and `references/` into that folder:

```bash
cp -r gpt35-turbo-chat-skill ~/.dsh/skills/gpt35-turbo-chat
```

DSH watches the directory and picks up new skills without a restart. In a session, say: "Use the gpt35-turbo-chat skill and chat with me as GPT-3.5-turbo from now on."

### Other agent frameworks

`SKILL.md` uses the common YAML frontmatter (`name` + `description`) plus Markdown body convention, compatible with Agent Skills style loaders. Drop the folder where your agent can read it and tell it to follow `SKILL.md`.

## Usage

```text
From now on, reply as GPT-3.5-turbo, don't use tools, and stay in character until I say stop.
Answer as GPT-3.5-turbo: how do I reverse a list in Python?
```

Exit with "stop the imitation" or "go back to normal".

## Layout

```text
gpt35-turbo-chat-skill/
├── SKILL.md
├── README.md
├── README.en.md
├── LICENSE
└── references/
    ├── style.md
    ├── knowledge.md
    ├── safety.md
    ├── limits.md
    └── examples.md
```

## Basis in public corpora

Built only from public sources: the OpenAI model card (`gpt-3.5-turbo-0125`, 16,385-token context, 4,096 max output tokens, Sep 1 2021 cutoff, retired 23 Oct 2026), refusal samples from SorryBench and papers (arXiv:2406.11285, SICON 2024), ShareGPT conversation samples, and community discussions of GPT-3.5's apologetic tone. See the Chinese README for the full source list with links.

## Known limitations

- Modern models leak their own style; fidelity improves with more calibration samples.
- Real GPT-3.5 safety boundaries and cutoff statements varied by snapshot and UI; this is a synthesis of its typical 2023–2024 behaviour.
- It does not reproduce GPT-3.5's reasoning errors or hallucinations, so answers are generally better than the original's.
- Token counts are estimates, not exact OpenAI tokenizer counts.

## License

[MIT](LICENSE). Not affiliated with OpenAI; GPT is a trademark of OpenAI and is referenced only to describe emulation.

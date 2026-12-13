# ace-flash-structure

**An Agent Skill for converting Lyria prose music prompts and 10-track `endless-*` album markdown catalogues into structured, instrumental-only [ACE Music v1 Flash](https://acemusic.ai) prompts for [narwhallice](https://github.com/MushroomFleet/narwhallice-windows).**

`ace-flash-structure` teaches AI coding and creative agents (Antigravity, Claude Code, Cursor, Codex, and other Agent Skills–compatible harnesses) how to add ACE-Flash square-bracket arrangement structures to instrumental music prompts **without ever corrupting the user's original prose** — preserving dirty prompting, deliberate misspellings, and trailing hex seed-walk codes byte-for-byte while respecting `audio.cpp`'s exact **4,096 Unicode code-point** limit and strict karaoke-safe instrumental rules.

---

## Why This Skill Exists

When adapting rich prose music prompts (such as Lyria descriptions or multi-track `endless-*` album catalogues) for local generation in **narwhallice** (`ACE Music v1 Flash` via [audio.cpp](https://github.com/0xShug0/audio.cpp)), generic LLM rewriting causes three common failures:

1. **Silent "cleanup" of dirty prompting:** LLMs routinely "fix" deliberate misspellings (`Russain` → `Russian`, `Chacago` → `Chicago`), normalize quirky phrasing, or strip/relocate trailing hex seed-walk codes (`0x9F3A1C7E`) whose exact position at the very end of the prompt perturbs the tokenizer and hash.
2. **Overflowing the 4,096 code-point limit:** `audio.cpp` checks `utf8_codepoint_count` across the combined `# Caption` and `# Lyric` wrapper and rejects requests over 4,096 Unicode code points instead of truncating.
3. **Accidental vocals or sung lyrics:** Unfiltered vocal keywords or plain text placed into the `# Lyric` slot can trigger unintended vocals in an instrumental-only workflow.

`ace-flash-structure` enforces strict guardrails so agents author clean, duration-matched section arcs while delegating deterministic assembly, budget shaving, and validation to **narwhallice**'s built-in MCP tools.

---

## Core Rules Enforced by the Skill

### 1. Sacred Prompt Preservation (Byte-for-Byte)
- **Never edit user prose:** The user's original prompt is copied byte-for-byte in full — no spell-checking, punctuation normalization, translation, reordering, or deduplication.
- **Additive only, prompt last:** All bracketed section markers and optional musical cues are prepended *before* the user's prompt so any trailing hex seed-walk code remains the final bytes of `caption`.
- **Echo, never correct:** When a section note echoes a word from the prompt, it preserves the user's exact spelling (`Chacago` stays `Chacago`).
- **Never truncate user text:** If the combined payload exceeds **4,096 Unicode code points**, only added section notes and middle sections are trimmed. If the user's prompt alone exceeds **4,061 code points**, the agent stops and informs the user instead of cutting a single character.

### 2. Verified `audio.cpp` Placement Modes
Supports all three placement modes in **narwhallice** for direct A/B listening tests:

| Placement Mode | Caption Content | `options.lyrics` Content | Best For |
| --- | --- | --- | --- |
| `caption_prefix` *(default)* | `[Intro - <note>]` … `[Outro - <note>]` + blank line + verbatim `<USER PROMPT>` | Empty *(defaults to `[Instrumental]`)* | General structured instrumental generation |
| `lyric_skeleton` | Verbatim `<USER PROMPT>` only | Tags-only bracket skeleton *(forces `language: "zxx"` instrumental in `audio.cpp`)* | A/B testing pure caption vs. dedicated lyric-slot structure |
| `structure_line` | Single `Structure: ...` summary line + verbatim `<USER PROMPT>` | Empty *(defaults to `[Instrumental]`)* | Compact single-line arrangement cues |

### 3. Karaoke-Safe Instrumental Policy
- **Strict default (`allowTexturalVoice: false`):** Strips vocal/voice terms from *added* section notes while leaving the user's original prompt completely untouched.
- **Opt-in textural voice (`allowTexturalVoice: true`):** Only when explicitly requested by the user, permits wordless textural voice cues *inside* bracket tag notes (for example, `[Breakdown - Wordless Female Vocal Pad]`), never sung words in `lyrics`.

### 4. Section Vocabulary & Duration Heuristics
Uses concise arrangement notes (2–6 words) formatted as `[Section - arrangement note]` across standard instrumental tags (`Intro`, `A Section`, `B Section`, `Groove A`, `Groove B`, `Theme A`, `Theme B`, `Hook`, `Call`, `Response`, `Interlude`, `Breakdown`, `Build`, `Climax`, `Instrumental Break`, `Pause`, `Outro`):

| Track Duration | Target Section Count |
| --- | --- |
| `≤ 60 s` | 3–4 sections |
| `61–150 s` | 5–6 sections |
| `151–240 s` | 6–8 sections |
| `241–420 s` | 8–11 sections |
| `421–600 s` | 10–14 sections |

---

## Works With narwhallice MCP Operator Seat

When paired with [narwhallice](https://github.com/MushroomFleet/narwhallice-windows) (`v0.1.7+`, **MCP Seat** enabled), the skill orchestrates the studio's deterministic MCP tools and built-in guidance resource end-to-end:

- **Inspect seat & guidance:** `get_seat_status`, `get_ace_structure_guidance`, and MCP resource `narwhallice://guidance/ace-flash-structure`
- **Convert deterministically:** `convert_ace_structure` (single track) and `convert_endless_album` (10-track `endless-*` markdown catalogues with `fixed`, `per_track`, or `spread` duration strategies)
- **Verify budgets & integrity:** Reports `budget.totalCodepoints / 4096`, `remainingCodepoints`, any trimmed notes or karaoke warnings, and checks `validation.verbatimSuffixOk === true`
- **Optional local generation:** Passes converted `caption`, optional `lyrics` (`lyric_skeleton`), `durationSec`, and album `tags` to `generate_song` and polls completion with `wait_for_song`

*(You can also install this skill standalone in harnesses without MCP connected to enforce the same sacred-prompt, 4,096 code-point, and karaoke-safe structuring rules manually.)*

---

## Installation

### Option 1 — Clone into Your Agent Skills Directory

Clone this repository into a folder named `ace-flash-structure` inside your harness's skills directory:

```bash
git clone https://github.com/MushroomFleet/ace-flash-structure-skill.git ace-flash-structure
```

Common skill directory locations:
- **Antigravity (global):** `~/.gemini/skills/ace-flash-structure/` (or workspace `.agent/skills/ace-flash-structure/`)
- **Claude Code (global):** `~/.claude/skills/ace-flash-structure/` (or project `.claude/skills/ace-flash-structure/`)
- **Cursor / Codex / Generic Agent Skills:** `<workspace>/skills/ace-flash-structure/`

### Option 2 — Copy `SKILL.md` Directly

Download [`SKILL.md`](SKILL.md) and place it at:

```text
<your-skills-directory>/ace-flash-structure/SKILL.md
```

Verify that your agent discovers the `ace-flash-structure` skill on its next session.

---

## Example Prompts

Once the skill is installed (and optionally connected to **narwhallice** over MCP), try asking your agent:

- *"Convert this Lyria prompt into an ACE Music v1 Flash structured prompt for a 90-second track — keep my exact spelling and trailing hex code untouched."*
- *"Read `endless-midnight-transit.md` and convert all 10 tracks for narwhallice using `spread` durations across 120–240 seconds, then report each track's code-point budget."*
- *"Run an A/B structure test on Track 3 using `caption_prefix` vs `lyric_skeleton` with a fixed seed in narwhallice."*
- *"Convert this ambient prompt with `allowTexturalVoice: true` so the breakdown includes a wordless vocal pad tag, then generate a 60-second track tagged 'Ambient' and 'Demo'."*

---

## Repository Contents

```text
ace-flash-structure-skill/
├── SKILL.md     # Agent Skill definition (YAML front matter + full ACE-Flash structuring protocol)
└── README.md    # Overview, rules, installation, and usage examples
```

---

## Related Projects & Licensing

- **Desktop Studio:** [narwhallice for Windows](https://github.com/MushroomFleet/narwhallice-windows) — local Vulkan-accelerated instrumental music studio with built-in MCP Operator Seat and deterministic ACE-Flash structure converter.
- **Model:** [ACE Music v1 Flash](https://acemusic.ai) (subject to the ACE Music v1 Flash Community License Agreement).
- **Inference Engine:** [audio.cpp](https://github.com/0xShug0/audio.cpp) (Apache 2.0).

---

## Citation

If you use **ace-flash-structure** in your workflow or research:

```bibtex
@software{ace_flash_structure_skill,
  title = {ace-flash-structure: an Agent Skill for lossless instrumental ACE Music v1 Flash prompt structuring},
  author = {Drift Johnson},
  year = {2026},
  url = {https://github.com/MushroomFleet/ace-flash-structure-skill},
  version = {0.1.7}
}
```

### Donate

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)

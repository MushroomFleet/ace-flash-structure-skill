---
name: ace-flash-structure
description: Convert Lyria prose music prompts and ten-track endless-* album markdown catalogues into structured, instrumental-only ACE Music v1 Flash prompts for narwhallice over MCP. Use whenever the user asks to convert Lyria prompts or endless albums to ACE Music v1 Flash, add ACE square-bracket structure tags, prepare prompts for local ACE generation, or run an endless album through narwhallice. Enforces byte-for-byte prompt preservation (dirty prompting, deliberate misspellings, trailing hex seed-walk codes), exact 4,096 code-point budgets, and strict karaoke-safe instrumental rules.
---

# ACE Flash Structure Converter (`ace-flash-structure`)

Prepare Lyria prose prompts and `endless-*` ten-track markdown albums for local instrumental generation in **narwhallice** (`ACE Music v1 Flash` via `audio.cpp`).

> **Canonical test vectors:** `src-tauri/tests/fixtures/ace_structure_vectors.json` is the single source of truth for all byte-for-byte, budget, voice, and markdown-parsing behaviors below.

## 1. Sacred Prompt Rules (NEVER Violate)

The user's prompt is art, not text to "clean up." Prompt writers intentionally use dirty prompting to perturb the text encoder and tokenizer:
- **Deliberate misspellings:** `Russain` (not "Russian"), `Chacago` (not "Chicago").
- **Unusual or fused words** chosen deliberately for encoder texture.
- **Trailing hex seed-walk codes** (e.g., `0x9F3A1C7E`) whose **exact position at the very end** walks the hash.

Hard rules:
1. **Copy the user's prompt byte-for-byte, in full**, into the `prompt` argument of `convert_ace_structure`. Never fix typos, normalize punctuation, translate, reorder, deduplicate, or trim interior words.
2. **Additive only, prompt last:** All structure blocks and optional musical cues go BEFORE the user's prompt so any trailing hex code remains the final bytes of `caption`.
3. **Echo, never correct:** When a section note reuses a word from the prompt, preserve the user's exact spelling (`Chacago` stays `Chacago`).
4. **Never cut user text:** If total length exceeds the **4,096 Unicode code-point** runtime limit (`audio.cpp` `utf8_codepoint_count`), let `convert_ace_structure` shrink added notes and drop middle sections automatically. If the user's prompt alone exceeds **4,061 code points**, stop and tell the user — never truncate it.

## 2. Verified `audio.cpp` Runtime Behavior

- Combined format: `"# Caption\n" + caption + "\n\n# Lyric\n" + lyrics + "\n"` (**21 code points** wrapper; **35 total** when `lyrics` is empty → `[Instrumental]`).
- Three `placement` modes supported by `narwhallice`:
  - `caption_prefix` *(default)*: `[Intro - <note>]\n...\n[Outro - <note>]\n\n<USER PROMPT>` with empty `lyrics`.
  - `lyric_skeleton`: pure `<USER PROMPT>` in `caption`, bracket tags in `options.lyrics` with `language: "zxx"` (verified live in `audio.cpp` `session.cpp:200` & `lyric_language.cpp:59`).
  - `structure_line`: single `Structure: ...` line above `<USER PROMPT>` with empty `lyrics`.
- **Instrumental / karaoke policy:** Keep `allowTexturalVoice: false` (default) unless the user explicitly asks to keep wordless textural voice cues (and even then, ONLY inside bracket tag notes like `[Breakdown - Wordless Female Vocal Pad]`, never sung words in `lyrics`).
- **BPM / Key / Time signature:** Never parse or strip them out of the user's prose. Only pass `bpm`, `keyscale`, or `timesignature` when the user explicitly requests UI/settings overrides.

## 3. Section Vocabulary & Duration Heuristic

Write short arrangement notes (2–6 words) after a dash: `[Section - arrangement note]`.
- Tags: `Intro`, `A Section`, `B Section`, `Groove A`, `Groove B`, `Theme A`, `Theme B`, `Hook`, `Call`, `Response`, `Interlude`, `Breakdown`, `Build`, `Climax`, `Instrumental Break`, `Pause`, `Outro`.
- Target section count vs. duration:
  - `≤ 60 s`: 3–4 sections
  - `61–150 s`: 5–6 sections
  - `151–240 s`: 6–8 sections
  - `241–420 s`: 8–11 sections
  - `421–600 s`: 10–14 sections
- Follow the prompt's own narrative ("opens quiet… builds… dissolves") when present; otherwise craft a fitting instrumental arc for its genre.

## 4. End-to-End MCP Workflow

1. **Check seat & guidance:** Call `get_seat_status` (or read resource `narwhallice://guidance/ace-flash-structure`) to inspect the user's configured `aceStructureMode`, `defaultPlacement`, and `defaultAlbumDurationSec`.
2. **Read the prompt or endless album:** Read the user's markdown catalogue (or single prompt). Confirm:
   - Target duration strategy (`fixed`, `per_track`, or `spread` across e.g. 120–240 s).
   - Placement (`caption_prefix`, `lyric_skeleton`, or `structure_line`) if running an A/B test.
   - Voice policy (strict karaoke default vs `allowTexturalVoice: true`).
3. **Author section plans:** For each track, write a concise `sections` array (`[{ "name": "Intro", "note": "..." }, ...]`) matched to the track's target duration and prompt narrative (echoing any dirty-prompting spellings verbatim).
4. **Convert deterministically via MCP:**
   - Single track: call `convert_ace_structure` with verbatim `prompt`, `durationSec`, `sections`, and optional `placement` / `bpm` / `keyscale` / `timesignature` / `allowTexturalVoice`.
   - Full album: call `convert_endless_album` with `filePath` (or `markdown`), `durationMode`, durations, and `trackSections`.
5. **Report budgets & warnings:** Present each track's `budget.totalCodepoints / 4096`, `remainingCodepoints`, any trimmed notes or karaoke warnings, and verify `validation.verbatimSuffixOk === true`.
6. **Optional generation:** Only when the user asks to generate audio, pass the converted `caption`, `lyrics` (if `lyric_skeleton`), `durationSec`, and album `tags` to `generate_song`, then poll with `wait_for_song`.

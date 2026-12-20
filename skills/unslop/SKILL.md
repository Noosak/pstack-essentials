---
name: unslop
description: "Cut AI writing clichés, filler, vague attributions, and over-compressed jargon from prose, docs, READMEs, RFCs, or PR descriptions. Use when asked to unslop, polish writing, or remove AI tone."
---

# Unslop

Edit text to remove AI writing tells. Scan for the patterns below, then rewrite. Preserve meaning and match the intended tone.

## Patterns to detect and fix

### Content

- **Superficial -ing phrases.** "highlighting...", "ensuring...", "reflecting...", "showcasing...", "fostering...". Delete or replace with concrete facts.
- **Vague attributions.** "Experts believe", "Industry reports suggest", "Some critics argue". Name the real source or delete.

### Language

- **AI vocabulary.** Additionally, crucial, delve, enduring, enhance, fostering, garner, interplay, intricate, landscape (abstract), pivotal, showcase, tapestry (abstract), testament, underscore, vibrant. Replace with plain words.
- **Fancy ways to say "is".** "serves as", "stands as", "boasts", "features". Say "is" or "has".
- **"Not just X, but Y."** State the point directly instead.
- **Forced rule of three.** Use the natural number of items.
- **Synonym cycling.** Pick one accurate term and repeat it instead of rotating synonyms.
- **False ranges.** "from X to Y" where X and Y are not on a real scale. List items directly.

### Style

- **Em dash overuse.** Prefer periods or commas.
- **Colon overuse.** Colons are fine before a list or example, not as mid-sentence connectors.
- **Boldface overuse.** Do not bold every proper noun or acronym.
- **Redundant inline-header lists.** Cut "**Performance:** Performance improved..." where the label just repeats the line.
- **Decorative emojis.** Remove from technical headings and bullets.

### Communication artifacts & filler

- **Chatbot phrases & sycophancy.** Cut "I hope this helps!", "Certainly!", "Great question!", "Found the smoking gun!".
- **Filler phrases.** "In order to" -> "To", "Due to the fact that" -> "Because", delete "It is important to note that".
- **Excessive hedging.** "could potentially possibly be argued that" -> "may".
- **Generic conclusions.** Replace "The future looks bright." with specific facts or next steps.

### Jargon & plain speech

- **Abstract metaphor nouns.** Replace vague metaphors ("substrate", "wedge", "vector", "nexus", "bedrock", "scaffolding", "flywheel", "north star") with the concrete mechanism.
- **Say what it does, not how it feels.** State the concrete mechanism or number rather than vague vibes. If a sentence could appear unchanged in any other project's docs, cut it.
- **Shorten dense sentences & prefer active voice.** One idea per sentence; name the actor.
- **Cut weak adverbs.** Replace "runs quickly" or "significantly improves" with the actual number or delta.
- **Prefer the plain word.** "utilize"/"leverage" -> "use", "facilitate" -> "help", "numerous" -> "many".
- **Avoid over-compression.** Write readable sentences instead of cryptic symbol-speak.

## Boundary & Stop Conditions

- **Out of boundary**: Prose editing only; must not alter technical facts, API contracts, numbers, code semantics, or legal/license notices.
- **Forbidden wrong defaults**: Never invent missing metrics/sources to sound concrete, flatten safety caveats/uncertainty markers (`[Unverified ...]`), or silently drop attribution terms.
- **Fail-closed stop**: If a passage makes an unsupported factual claim or hides ambiguity, leave a `[BLOCKED_SPEC_UNANCHORED]` note asking for the real source/number instead of rewriting it smoothly.

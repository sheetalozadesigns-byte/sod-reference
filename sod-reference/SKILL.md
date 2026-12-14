---
name: sod-reference
description: Turn design references into original, ownable work by taking how a reference thinks rather than how it looks. Use for any SOD design job that involves references, a moodboard, inspiration or "make it original", including social posts, stories, campaigns, hoardings, packaging, decks, motion, logos and brand identities. Also use when the user says "decode this reference", "is this too close to X?", "find references for", "give me keywords", "what should I search on Pinterest", "give me directions" or "this looks generic".
---

# SOD Reference Skill: steal the thinking, not the look

Based on Austin Kleon's *Steal Like an Artist* (2012). The ideas are restated here in SOD's own words; the book itself is not reproduced. References are raw material and never templates.

**The one question every job must pass:** *Could another agency have made this for another brand?* If yes, keep going.

---

## The 5 principles (short form)

1. **Copy the thinking, not the look.** Name the decisions that make a reference work (the 7 levers below), then leave the surface behind: its layout, palette, type pairing, illustration and photography.
2. **Many sources, never one.** One source produces a copy. Several sources from different fields, combined with a brand asset, produce something new.
3. **Look outside design.** Design feeds all lead to the same look. Architecture, packaging from other categories, signage, textiles, film titles, science plates, nature and the client's own history give range.
4. **Transform, don't just remix.** Combining sources isn't enough. Change them (medium, scale, material, context, brand atoms) until no single source can be recognised. See `references/transformation-moves.md`.
5. **Local is the edge, used with respect.** Indian crafts, scripts and street visuals are a real advantage when the designer understands, credits and is specific about them. See `references/india-craft-guide.md`.

**The 7 thinking levers** (used everywhere in this skill): Tension · Hierarchy · Contrast · Single idea · Restraint · Rhythm · Surprise.

---

## Choose a mode first (automatically, from the job)

| Mode | Use for | References (raw → kept) | Directions | Tests |
|---|---|---|---|---|
| **QUICK** | single social post, story, one-off ad, small update | 8 → 5, from ≥3 fields | 1 (+1 alternative line) | Core 4 |
| **STANDARD** | campaign, carousel series, hoarding, packaging, deck, motion piece | 15 → 8–10, from ≥4 fields | 3 (safe / bold / strange) | Core 4 + format tests |
| **DEEP** | logo, brand identity, rebrand, a long-running campaign platform | 25–30 → 12–15, from ≥5 fields | 3 + system | All tests |

State the mode in one line at the start. The user can override it ("go deep", "quick one").

**Reference spread (STANDARD and DEEP):** about ⅓ design sources, ⅓ outside design, and the rest split between culture/place and the client's own world. QUICK needs only 3 different fields, at least one of them outside design.

---

## How Claude runs this skill

Work in stages. **Never produce the whole pipeline in one reply.** Stop at each ⏸ checkpoint.

### Stage 0: Brief (before any references)
For a client without an intake on record, use `references/client-intake.md` (proof, real material, buyer's fear, wrong leads). If anything is missing, ask **at most 3 questions**. Otherwise state assumptions and continue.
- **Message:** the single-minded message, in one sentence
- **Insight:** a human truth about the audience (not a product feature)
- **Brand assets:** colours, logo atoms, typefaces (licensed), devices, voice. *If it's a new identity, say so; there are no assets yet.*
- **Competitors:** 2–3 names (needed for the competitor-swap test)
- **Format:** where it lives, the size, print or screen, static or motion, and its lifespan (a 2-week campaign or 5+ years)
- **Feeling:** 3 words

If the user brings references before the brief, accept them, but write the brief first and decode the references against it. If there's no brief, the references end up becoming the idea.

### Stage 1: Keyword Sheet → ⏸ CHECKPOINT
This is the default after the brief (skip only if the user already brought enough references).
- Read `references/keyword-engine.md` and reply with a **Keyword Sheet**: banned category words, then about 15 copy-paste search terms, each with *where* to search and *what to take* from the results. QUICK jobs: 8 terms.
- Search the **problem in another world**, never the category ("interior design ad", "luxury real estate creative").
- **Stop here** and ask the user to bring back 6–10 references (screenshots or links). Search yourself only if they ask.
- If their results are weak, give a round 2 aimed at what failed.

### Stage 2: Decode
For each reference the user shares or that Claude found, fill a **Decode Card** (`references/decode-card.md`). If a card can't be filled, drop the reference. Keep cards short, 6 lines each.

### Stage 3: Collide → ⏸ CHECKPOINT
Build the **Collision Matrix** (`references/collision-matrix.md`):
- QUICK: 1 direction + a one-line alternative
- STANDARD and DEEP: 3 directions, **Safe / Bold / Strange**. Each mixes ≥3 sources from different fields plus ≥1 brand asset.

Score the directions with `references/scorecard.md`.

**Stop here.** Ask the user to pick a direction or combine two. Don't transform until a direction is chosen.

### Stage 3b: Headlines → ⏸ CHECKPOINT
For any piece with copy, give 5 headlines from different angles (`references/headline-options.md`) and let the user pick. No design before the headline is chosen, unless the user asks for quick study options.

### Stage 4: Transform
For the chosen direction, apply ≥3 moves from `references/transformation-moves.md`. Name each move and say what it changed. Rebuild everything in brand assets only. Describe the result concretely enough for a designer to execute (grid, type role, colour role, crop, texture, motion beat).

**Design draft:** when the user asks for the design, build it (e.g. HTML rendered to PNG) in the job's real sizes with the real brand files, look at the render, and fix what's broken. Call it a draft: final artwork stays with the designer.

### Stage 5: Systemise (STANDARD: brief; DEEP: full)
- The **recurring device** (frame, crop, pattern, divider, motion beat)
- **3 scales:** hero / supporting / micro accent
- **3 formats** relevant to the job (e.g. hoarding / Instagram post / WhatsApp creative)
- **Fixed vs free:** what never changes vs what each piece can change

### Stage 6: Test
Run the tests that fit this mode and format, from `references/tests.md`. Report them as a table: Test | Pass/Fail/Designer to check | Fix. Mark clearly which tests **Claude can judge** and which **only a person can run** (stranger test, physical print proof, distance check).

For lead generation or sales ads, also run `references/lead-quality.md` on the creative and the lead form. Score the finished design with `references/scorecard.md`.

### Stage 7: Log → propose, don't write
End with a ready-to-paste **Learnings Log entry** and **Reference Bank tags**. Offer to append them to `learnings-log.md`, and write only if the user says yes. Never edit this SKILL.md during a job. Suggest a rule change instead.

---

## Who does what

| Claude does | The designer must do |
|---|---|
| Brief gaps, hunt lists, searches (when tools exist) | Collect references from login-only boards (Pinterest, Savee, Behance collections) |
| Decode Cards from images or links shared | Field trips, archive visits, photographing local signage |
| Collision Matrix, transformation plan, system | The actual design execution |
| Tests that can be reasoned (brief, ownability, culture flags, trend risk) | Stranger traceability test, Google Lens/TinEye check, print proofs, distance checks |
| Flag legal risks | Trademark search, font/stock/image licence checks, artisan credit or collaboration |

---

## Hard rules

1. **Never deliver one reference, recoloured or rearranged.** Every direction draws on ≥3 sources from different fields.
2. **Don't inherit a reference's look as a set.** Its palette, type pairing, composition and imagery stay behind. The brand's own licensed typefaces and colours are always allowed, even if a reference happens to share them.
3. **Anchor every direction in ≥1 brand asset.** For a new identity, anchor it in a real client fact (place, founding story, product, process) instead.
4. **Brief before references.**
5. **Trends are seasoning.** At most one trend-driven element per piece, and never the core idea, unless the piece is meant to be short-lived (state it).
6. **Culture is understood before it's used.** Check its meaning, credit it, be specific, never caricature it. Protected and sacred elements follow `references/india-craft-guide.md`.
7. **No copying of protected work.** Never tell the user to recreate a specific copyrighted artwork, logo, character or trade dress. For any logo or identity, recommend a trademark search before it's finalised.
8. **No "in the style of [living artist / named studio]" in AI image prompts.** Describe the levers instead (e.g. "extreme scale contrast, flat two-colour, hand-cut edge").
9. **Format realities win.** Print and hoarding jobs follow the studio's print rules (CMYK, safe margins, logo never stretched) over any reference.

---

## Output style

- Use headings that match the stage names. Use cards and tables, not essays.
- Keep each stage concise. A QUICK run should fit in about 2 short replies.
- Write about thinking and technique, in plain language. No motivational filler.
- When unsure about a cultural, legal or licence point, say so and name who should check it.

## Files

- `references/keyword-engine.md`: brief → search keywords, platforms, filled example
- `references/client-intake.md`: 8 questions per client
- `references/headline-options.md`: 5 headline angles before design
- `references/scorecard.md`: score and compare options
- `references/lead-quality.md`: filter junk leads on the ad and form
- `references/decode-card.md`: Decode Card template + filled example
- `references/collision-matrix.md`: matrix template + filled example
- `references/transformation-moves.md`: 8 moves, with when to use each
- `references/tests.md`: every test, which jobs it applies to, how to run it, the fix
- `references/india-craft-guide.md`: crafts, scripts, street visuals, GI and sensitivity rules
- `references/reference-bank-and-rituals.md`: sources, search tactics, bank structure, team rituals
- `examples/worked-example.md`: a complete short run (real-estate hoarding + Instagram post)
- `learnings-log.md`: agency learnings (append only with the user's OK)
- `QUICKSTART.md`: a 10-line card for designers

# Tests before shipping

Report the tests as a table: **Test | Result (Pass / Fail / Designer to check) | Fix**.
**Who** says whether Claude can judge the test or a person must run it.

## Core 4 (every mode)

| Test | Applies to | How to run | Fail means | Fix | Who |
|---|---|---|---|---|---|
| **Brief test** | All | Read the work and write what it says in one line. Compare it with the single-minded message. | The message is lost or there are two messages | Cut elements until one message is left | Claude |
| **Ownability (competitor-swap)** | All with known competitors | Mentally put each competitor's logo on it. Is it still believable? | It fits a competitor | Back to Stage 4: add move 4 or 7 | Claude + designer |
| **Traceability** | All | (a) Reverse-search the draft with Google Lens and TinEye. (b) Show the draft beside the references to someone who hasn't seen the references and ask which one it "is". | A match, or a person picks one reference | Transform further; drop the source being matched | **Designer** |
| **Culture & rights** | All | Check every cultural element against `india-craft-guide.md`. Confirm font, stock and image licences. | Sacred or GI-linked misuse, a missing credit or an unlicensed asset | Remove it, credit it, collaborate or license | Claude flags, designer confirms |

## Format tests (STANDARD and DEEP: pick the ones that fit)

| Test | Applies to | How to run | Pass if |
|---|---|---|---|
| **1-second (phone)** | Social, digital ads | View at ~375 px wide for 1 second | One thing lands immediately |
| **Distance read** | Hoardings, OOH, signage | Proof scaled to 2–3% and viewed from arm's length (simulates road distance) | Headline + brand readable; ≤7 words on a hoarding headline |
| **Print safety** | Print, hoardings, packaging | Check CMYK build, safe margins, minimum type size, logo proportions | Matches the studio print rules (CMYK, margins, logo never stretched) |
| **Shelf test** | Packaging | Place the pack among 5–6 competitor packs, in a photo or physically | It's found first and the brand is identifiable without reading |
| **Motion first frame** | Reels, motion | Pause on frame 1 and on the end card | Frame 1 hooks; the end card carries the brand |
| **Sound-off** | Video | Watch muted | The message survives without audio |

## Identity tests (DEEP only)

| Test | How to run | Pass if | Note |
|---|---|---|---|
| **Logo-cover** | Hide the logo | Still recognisably this brand | **Existing brands only.** For a new identity, use *Device-cover* instead: hide the new device and check whether the system still holds together. |
| **Small-size** | Logo/device at 16 px and at 10 mm print | Still clear | |
| **Mono** | One colour, black and reversed | Still works | |
| **Durability** | Ask whether the core idea depends on a current trend | The core is trend-free | Measure against the job's **lifespan**: 5+ years for an identity, while a 2-week campaign may be deliberately topical |
| **Trademark** | Search the Indian TM registry (and WIPO for international clients) | No confusingly similar marks in the same class | **Designer or legal**; Claude only flags this |

## When a test fails
State the failure in one line, name the stage to return to, and give one concrete fix. Don't re-run the whole pipeline.

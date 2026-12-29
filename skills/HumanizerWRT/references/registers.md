# Register: book-length story vs. everyday talk

Load this when there is no author voice profile (`voice-profile.md` §1 found nothing) and
the piece is clearly one of two shapes. It is additive on top of `markers.md`, not a
replacement for it: Layers 1 to 4 there are register-neutral and still apply.

**Decide first, briefly:**
- Characters, scenes, a plot, prose meant to carry a reader through chapters, a novel or
  book-length story (this is the case the user meant by "story mode": a real book, not a
  500-word prompt response) → **STORY**.
- A message, reply, DM, text, caption, note: something read once and acted on → **EVERYDAY**.
- Neither (essay, report, documentation, business prose) → use `markers.md` and
  `always-on.md` alone. Most of what they already say is register-neutral.

Both checklists below come from research **independent of the AI-detection literature**:
every source is pre-2018, so none of it was written with "sound human to beat a detector"
in mind. That is deliberate. It is evidence of what the two registers actually are, not
evidence shaped by the thing this skill is trying to avoid.

## STORY (novel, book, long-form fiction)

Sourced from authors' own stated craft, not corpus statistics. Use it alongside the
quantitative bands in `human-bands.json`, which were measured on short fiction (300 to
900 words, r/WritingPrompts). Treat those bands as a floor that holds across a chapter,
not a ceiling tuned to novel length; nobody has published book-length percentiles.

- **Rhythm is heard, not computed.** DeLillo describes a sentence as holding only so
  many syllables before one more is wrong, and says he will shade a word's meaning just
  to keep the beat (Paris Review, *Art of Fiction*). Le Guin's position in *Steering the
  Craft* (2015) is explicit: varying length is what creates rhythm, not uniform
  shortness. Read a scene aloud before trusting it.
- **Cut relentlessly.** Strunk's Rule 17 in *The Elements of Style* (1918/1959 rev.
  White): "Omit needless words... every word must tell." Zinsser's *On Writing Well*
  calls clutter "the disease of American writing." Dillard's *The Writing Life*
  describes throwing away whole opening sections rather than patching them. Five authors,
  five decades, independently landing on the same rule, this is the strongest-attested
  principle in this file.
- **Distrust adverbs and adjectives, as a default, not a ban.** King's *On Writing*
  (2000): "the road to hell is paved with adverbs." Zinsser makes the same case for
  modifiers generally. (Twain's "when you catch an adjective, kill it" is widely quoted
  but the primary source could not be independently confirmed here; treat it as
  folklore alongside King's and Zinsser's documented versions, not a replacement for
  them.)
- **Stay invisible.** Elmore Leonard's master rule (*NYT*, 2001): "if it sounds like
  writing, I rewrite it." The craft goal is prose the reader stops noticing as prose.
- **Omission is active, not a gap.** Hemingway's iceberg theory (*Death in the
  Afternoon*, 1932): a writer who fully understands the material can leave most of it
  unstated and the reader still feels its weight. This is the authenticated version of
  "show, don't tell." (The "Chekhov glint of broken glass" line often attached to this
  idea is not genuine Chekhov. Quote Investigator traces the popular wording to a 2002
  compilation; his actual letter described a bottle shard on a mill dam, not glass. Use
  the iceberg citation, not the Chekhov one.)
- **Structure carries meaning; it is not decoration applied after.** Didion's "Why I
  Write" (1976): rearranging a sentence changes what it means "as definitely... as the
  position of a camera alters the meaning of the object photographed." Where a scene
  opens, whether a line ends hard or trails off, what order the clauses come in, these
  are content decisions.
- **Repetition over synonym-hunting.** Same rule as `markers.md` Layer 1, independently
  attested in craft tradition rather than corpus statistics: Le Guin treats controlled
  word repetition as a rhythm tool, and the "said-bookism" convention in craft writing
  holds that swapping "said" for "exclaimed/mused/retorted" distracts more than it
  helps, unless the character's manner of speaking actually changed.

## EVERYDAY (chat, DM, text, casual note)

Sourced from pre-2018 corpus-linguistics measurement of how people actually write
casually, not from craft advice. This grants *more* permission for casualness than
`always-on.md`'s universal minimum, specifically for this register; don't carry it over
to formal prose.

- **Fragments and dropped subjects or articles are normal, not sloppy.** Herring's
  "Grammar and Electronic Communication" (2012) documents elided articles and subject
  pronouns concentrated in brief, synchronous modes (chat, IM, SMS), driven by keystroke
  economy and speech-like chunking, not error.
- **Coordination over subordination.** Clauses strung together with "and"/"but" rather
  than nested with subordinators, producing uneven, sometimes run-on structure. The
  unevenness is part of the register; don't smooth it into balanced clauses.
- **Contractions and speech-like function words at high density.** Biber's *Variation
  Across Speech and Writing* (1988), Dimension 1 ("involved" production): first- and
  second-person pronouns, contractions, present tense and discourse particles cluster
  together in affective, interactive registers. This runs denser than the fiction
  contraction band in `human-bands.json`; don't apply that band here.
- **End punctuation is optional; internal punctuation is not.** Baron & Ling's SMS
  corpus study (2011) found only about 29% of multi-sentence texts carried a closing
  period, because hitting send already marks the boundary. Internal commas and stops
  inside a message survive at a normal rate.
- **A small, habitual abbreviation set, not inventive abbreviation.** Crystal's *Txtng:
  The Gr8 Db8* (2008): abbreviations run under 10% of words even among heavy texters,
  and the set is conventionalized (lol, u, wanna), not improvised per message.
- **Spoken discourse markers surface in writing.** "So," "like," "anyway," "just,"
  carried over from speech and routinely edited out of formal prose (Tagliamonte's
  corpus work on youth internet language).
- **Word repetition, same rule as STORY, independently confirmed here too.** Casual
  writers reuse the same word for the same thing; reaching for a synonym each time is
  itself a mark of editing, not of speed.

## Don't cross them

STORY's rhythm in a chat reply reads performed. EVERYDAY's fragments in a novel's prose
read thin. The guardrails in `markers.md` (G1 to G5) apply to both registers without
exception: no planted typos or fake hesitation in either one, no invented specifics, and
informality (the EVERYDAY checklist) is a register match, not a disguise, it only
belongs where the register actually warrants it.

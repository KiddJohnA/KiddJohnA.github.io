# THE WORDMATHS REQUEST — how an AI asks the model

Wordmaths is a computational model by **Jack Kidd (Chron)**: any subject,
figured through 22 fixed variables. This document is the request spec —
how an AI (or any program) asks the model to figure a subject, and what
the model sends back. The AI does not imitate the figuring; it sends a
request and the engine (`wordmaths.py`) does the figuring.

## The fixed identities

The variables never change meaning. Only the words assigned to them do.

| Var | Identity | Var | Identity |
|---|---|---|---|
| A | Principle | C | Context |
| B | Purpose | D | Domain |
| X | Primitive | E | Emotion |
| Y | Protocol | F | Intention |
| Z | Product | π | Cycle |
| i | State | φ | Step |
| j | Condition | e | Probability |
| N | Set | ℏ | Planck |
| h | Time | σ | Summation |
| | | γ | Scale |
| | | δ | Change |
| | | σ′ | Options |
| | | Ω | Answer |

The grammar: **B = √A** (the purpose is the root of the principle) ·
**X = A·N** (the principle spread over the set) · **Y = f(X)** ·
**Z = X·Y** (the product) · **i = √−A**, **j = √−n** (the shadow
branches) · **D = N × R** (the set crossed with its real output — R is
the elements of Ω, the things in real life) ·
**Ω = lim(ℏ→0) Σ[(γδ)/σ′]** — the answer, which loops back to A.

N is the natural numbers, 1, 2, 3, …, running on — not the set {1, 2, 3}.

The statement prints **If A to B, then X & Y is Z, or (i) while (j)
for N**. **Given** is the where-block, which prints first. The
parenthetical — (i) and (j) — is not read aloud: it is in the head,
imaginary and creative, like a balance in a spreadsheet. **(i or j) × B**
balances toward the purpose, so Ω always resolves non-negative. **Or is
not else**: the "or" part is the dependencies for iterating the function
over the set, and B is for balancing.

## The figure shape

A full figuring runs six sections, in this order: **Given / Where / If /
Data / Proofs / Essay**. Data comes before Proofs. Where holds only the
22 single variables; A·A and A·B are solved in Proofs. The work runs D
first, then C: D is the domain, N × R, figured whole, one word per cell;
a context is a transformation of the domain, operating the set for a
difference (E), by an operation (F). The Essay closes on the line "One
[term] in, [answer] out" and carries references to sources online for
the terms in real life.

## The request

Send one JSON object: a `term` and a `words` map with **all 22
variables**, one plain word (or short phrase) each — one term per
variable, no redundancies.

```json
{
  "term": "Music",
  "words": {
    "A": "Music", "B": "Performance", "X": "Sound", "Y": "Playing",
    "Z": "Song", "i": "Silence", "j": "Listening", "N": "Notes",
    "h": "Time", "C": "Room", "D": "World", "E": "Joy",
    "F": "Expression", "π": "Chorus", "φ": "Beat", "e": "Chance",
    "ℏ": "Note", "σ": "Album", "γ": "Volume", "δ": "Remix",
    "σ′": "Genres", "Ω": "Anthem"
  }
}
```

Rules for the asking AI:
1. **Fill the words from the subject, not from the model's habits.** Each
   word should be the subject's own term for that slot (Music's primitive
   is Sound; Coffee's is Beans).
2. **One word per variable.** If two words compete for a slot, the
   stronger one takes it and the other belongs in a nested figuring.
3. **Do not invent readings.** The numbers (γ, δ, σ′, Ω) come from the
   engine, not from the asker.

## The response

`wordmaths_request.compute(request)` returns:

- `statement` — the intelligent statement printed from the words.
- `readings` — the model's numbers: `omega` (Ω ≈ 4.0641 for a whole
  figuring), `gamma0` (the scale), `delta` (the change), `sigma_prime`
  (the spread of options), `d` (the domain tally, ΣD).
- `sentences` — one figured sentence per variable, in model order.
- `close` — the loop-back line: *then B to Z is A*.

Run it:

```bash
python3 wordmaths_request.py examples/music.json      # JSON result
python3 wordmaths_request.py --markdown request.json  # full figuring, markdown
python3 wordmaths_request.py --demo                   # the Music example
```

## The Laws Layer

The seven classic A & B laws as derivations on the seed identities,
appended to the model — not a replacement. Law-derived identities stay
pure to the maths, solved forms only, no added words. The full text is
in `laws-applied-to-the-model.md`.

- **Template — Pythagoras.** A² + B² = C², read as Principle² +
  Purpose² = Context². Gave the triangle, congruence as proof, and √2
  as the diagonal that forces N into R.
- **Distributive law → the Data matrix.** X = A·N distributes A over the
  whole set; the rows of the D matrix are the distribution, written out.
- **Fundamental theorem of calculus → σ and δ are inverses.** Summing
  all the deltas rebuilds the whole; Ω's own formula is a limit of sums.
- **Fechner's law → γ, the scale of feeling.** Feeling grows as the
  logarithm of the stimulus; γ measures contexts in ratios, not amounts.
- **Fundamental theorem of arithmetic → every product factors back.**
  Every Z factors back to its X and Y, and only to them — the reverse
  gear, analysis.
- **Law of large numbers → the long run, everywhere e rides.** Averages
  of many trials converge; the same term figured across many contexts
  converges to its stable reading.
- **Fourier's theorem → every product decomposes into tones.** Any Z
  decomposes into its sine components; synthesis and analysis are
  inverses, the same pair as σ and δ.
- **Bayes' theorem → e updates when evidence lands.** The figuring
  starts as a prior; only findings the evidence actually supports update
  it. The honest edge: commutativity holds in the skeleton, not the
  flesh — in words, order carries meaning, and the model marks where a
  law stops.

## What this is for

- **AI assistants** that want to figure a subject *in the model* instead
  of guessing at its shape: send the request, present the response.
- **The Chron Codex app** — the same request/response pair is the app's
  core call.
- **Anyone** — the engine runs anywhere Python 3 runs. No dependencies.

*Model, engine, and this spec © Jack Kidd / Chron. All rights reserved.
The figuring is the author's; implementations of the request format
should credit Chron and link this repository.*

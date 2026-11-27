# Sketchpad Reconstruction

## Objective

Produce a complete plain-text TX-2 M4 assembly listing for Ivan
Sutherland's Sketchpad.  The listing must assemble with a documented
cross-assembler and reproduce the printed octal words where those words
survive.  A readable C translation is a later deliverable.

## Runtime Target

Run the recovered TX-2 machine image in a web browser through WebAssembly.
The simulator already contains the `tx2-web` WASM crate and browser
interface.  Extend that runtime with the display, light pen, switches, and
other devices that Sketchpad requires.  Keep the recovered assembly and
its assembled machine image authoritative.  Use the later C translation
as a readable reference implementation and an optional second WASM build.

## Preserved Baselines

| Material | Upstream commit | Local marker |
| --- | --- | --- |
| TX-2/Sketchpad | `1263829ba8561d03b5c364bf7e339e5dd2d400ed` | `upstream-baseline-2026-09-14` |
| TX-2/TX-2-simulator | `8757845b8aeb1777c73ee2b9ad2885dd66e26288` | `sketchpad-reconstruction-baseline-2026-09-14` |
| CHM Historical Highlights Documents Repository | `31425aaad4268b6b225409b1e1b21c5c8076a0a6` | Pinned source URLs in `sources/README.md` |
| TX-2 Users Handbook, November 1963 | Internet Archive item `tx-2-users-handbook-nov-63` | SHA-256 in `sources/SHA256SUMS` |

The reconstruction branch starts at the unmodified Sketchpad baseline.
The simulator remains in a separate sibling checkout.  Changes to the
simulator must use their own branch and commits.

## Toolchain Baseline

- Host: macOS 15.7.3 on x86_64.
- Cargo: 1.98.1 (`797e8a9bc`, 2026-08-05).
- Rust: 1.98.1 (`48a229cea`, 2026-09-01).
- Simulator workspace build: successful.

Build the simulator:

```sh
cd TX-2-simulator
cargo build --workspace
```

Run the Sketchpad assembly check:

```sh
cd TX-2-simulator/sources/Sketchpad
./scripts/assemble.sh
```

## Unmodified Assembly Baseline

At the time Graham Goudeau began the reconstruction work, the
assembler failed at line 451 of sk.tx2as, but that problem with the
Sketchpad source was recently solved (in commit
119d62507ba18d63c043b86c253f985dce73599f), so now assembly fails for a
different reason, at line 656.

```text
+sk.tx2as:851:39
+found arrow after an unexpected macro terminator
```


## Current Assembly Frontier

Some of Graham Goudeau's repairs identified as "R..." have been
skipped as they were not necessary, but they are indicated in the
table below, along with the changes that have been applied.

```text
+sk.tx2as:2649:78
+found `*` after the `LGORR` macro invocation
```

### Apparent MOVEB definition/use inconsistency

Here is the macro definition for MOVEB:

```
[meta file_name=102726903-05-01-acc.pdf pdf_page=16 doc_page=14 type=macros proof=1]
[Page header: "IES 2XMX 012"]
[...]
@hand@@hand@DEF MOVEB|A@times@B@arr@C@times@D
T1=A
T2=C
SKN@sub_T@@sub_1@B
SUZ@sub_T@@sub_2@D
MKN@sub_T@@sub_2@D
@hand@@hand@EMD
```

Here are the calls to this macro; they don't seem to use the pipe
symbol `|`:

```
[meta file_name=102726903-05-01-acc.pdf pdf_page=24 doc_page=22 type=code proof=1]
[Page header: "IES 2XMX 002"]
[...]
47LITEIT@arr@
                MOVEB@times@DESIGNATED@arr@22@times@PAGE1
[...]
[meta file_name=102726903-05-01-acc.pdf pdf_page=35 doc_page=33 type=code proof=1]
[Page header: "IES 2XMX 015"]
                MOVEB@times@ATPOINT@arr@21@times@DESTS
```

## Validator Changes

The sibling TX-2 simulator checkout uses branch
`sketchpad-reconstruction`.  Commit `d3d1d9b` expands simple macros inside
RC words and treats an omitted pipe address as zero.  Commit `4d6bf6c`
adds the M4 exclusive-OR operator as `@xor@`.  Commit `81e83f9` accepts
bare zero-parameter macros.  The complete workspace test suite passes.

## Evidence Order

Use the strongest available evidence first:

1. Printed octal output beside the original source line.
2. A second occurrence in either surviving Sketchpad listing.
3. M4 syntax and TX-2 instruction encoding.
4. Local symbol, macro, control-flow, and data-flow constraints.
5. Behavior described in Sutherland's thesis and related primary records.
6. A semantic reconstruction with no direct textual witness.

## Change Classes

Every source change must have one class in the Git commit message and in
the reconstruction log.

- `mechanical`: The change preserves known source meaning and only changes
  representation or assembler compatibility.
- `verified`: Printed octal output or another primary copy proves the
  reconstructed text.
- `inferred`: Program constraints select one reading, but no direct copy
  proves it.
- `partly corroborated`: Some other source confirms a particular
  reading, though there is no way to know that the other source
  and the Sketchpad code were consistent and contemporaneous.
- `speculative`: More than one reading remains plausible.
- `wild-guesses`: Almost any reading could be possible (we try to only
  make changes of this kind in order to work around a problem that
  would otherwise prevent progress entirely).

Do not place speculative (or guesswork) text in the canonical assembly
file unless the file marks it clearly and the log records the
alternatives.

Where we have used "guesswork" the idea behind this is that we can try
to get the Sketchpad program partly working, and then come back to
those guesses, and try to determine from the behaviour of the program
which instruction is likely correct.

## Reconstruction Log

| ID | File and location | Class | Evidence | Result |
| --- | --- | --- | --- | --- |
| R000 | `sk.tx2as:451` | baseline | Assembler diagnostic and upstream limitation documentation (but this is out-of-date, as mentioned above) | Compound macro glyph blocks parsing. |
| R001 | `sk.tx2as:2132` | speculative | (unreadable but originally transcribed as @delta@)@square@@hamb@ is most likely to be either @alpha@@square@@hamb@ or @beta@@square@@hamb@ since those are the only two macro definitions of that form.  It's hard to say which is more likely. However, the @alpha@ version has 2 arguments, and that's how many we see on this line. | Replace the @delta@ with @alpha@ |
| R002 | `sk.tx2as:453-461`, `2988`, and `3054` | mechanical | Printed logical-AND glyph; Users Handbook section 6-4.5; assembler glyph table (but this is out-of-date, as mentioned above)| Markup `@and@` replaces the unsupported ASCII caret transcription marker. |
| R003 | `sk.tx2as:484` | verified | Later `GORR` copies at `sk.tx2as:3112` and `sk2.tx2as:691,3809` (but this is out-of-date, as mentioned above) | Explicit zero preserves the printed blank address and satisfies the parser. |
| R004 | `sk.tx2as:492-504` | mechanical | The source invokes `ERROR1` only after both definitions; validator uses one-pass macro lookup | Obsolete since the assembler now supports calling macros before they are defined. |
| R005 | `sk.tx2as:657,678,696,718,3189,4157,4178,4196,4218` | mechanical | Printed compound XOR glyph; Users Handbook section 6-2.7 | Markup `@xor@` replaces the unsupported compound-glyph name `@circled_v@`. |
| R006 | `sk.tx2as:830,832` | wild-guesswork | Very blurred glyphs, mostly guesswork | Read both missing bit numbers as `8`; we will need to come back and try to verify these changes on the basis of the behaviour of the program. These lines were marked with "XXX: GUESSWORK".|
| R007a | `sk.tx2as:885,887,888` | speculative | PDF pages 24 and 25; surrounding uses of subscript use `α` with 47TABLE, it's a reasonable assumption that the unreadable blob is also `α` | Restore three `α` subscripts |
| R007b | `sk.tx2as:947,975` | partly corroborated | PDF page 25; bit values in SKZ/SKN instructions matched with the button functions described in Appendix E of the Sutherland thesis | Restore draw selector `1.8`, and constraint selector `2.8`. |
| R008 | `sk.tx2as:2409` | wild-guesswork | PDF page 51; illegible blob, but there is no `GARB8` tag | Assume illegible characer is `3`, producing `JPQ GARB3`. |
| R009 | `sk.tx2as:2501` | speculative | PDF page 53; repeated `META|α LIST` forms elsewhere | Preserve the printed subscript position of the pipe with `@sub_pipe@`; it is likely that a subscript pipe symbol was incorrectly read as a normal pipe symbol in the transcription process. |
| R010 | `sk.tx2as:3487` | verified | The text clearly reads `HEADER` rather than `HEADERS`, this was just a transcription error | Correct `HEADERS` to `HEADER`. |

## Publication Gate

The upstream Sketchpad repository has no license file.  The Computer
History Museum also limits reuse of its scans.  Confirm publication rights
before a public fork or release.  Keep downloaded scans outside Git.

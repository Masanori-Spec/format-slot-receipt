# FormatSlotReceipt

[配布ZIPをダウンロード](./FormatSlotReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Review Java Formatter argument binding across translated or refactored message patterns.** Free offline Python CLI · MIT · optional actual JDK consumer.

日本語（配布ZIP内: `README.ja.md`） · Sources and verification（配布ZIP内: `VALIDATION.md`）

## Why

A notification's approved pattern used three ordinary substitutions. In a revised pattern an editor explicitly addressed the second argument, but left the following ordinary substitutions unchanged. Java Formatter's explicit and relative references do not advance its independent ordinary-index counter. With arguments X, Y, Z, a pattern "%2$s %s %s" renders Y X Y, not Y Z or X Y Z. The relative flag < reuses the last consuming argument, even across literal percent and newline directives. Equal displayed text can hide a different source argument.

FormatSlotReceipt reviews each consuming specifier against an explicitly mapped old occurrence, a protected candidate occurrence, or a free occurrence. It changes only authorized argument selectors while preserving all literal text and conversion characters of the candidate. A small dynamic program tracks the next ordinary index and previous argument across the pattern and minimizes the number of modified selectors. It then writes a checked pattern/sample catalog for an actual Java Formatter consumer. It does not edit existing source or localization files.

## Try

Python 3.10+ (standard library). Optional consumer needs an installed JDK 21 source launcher. Unzip and use fresh output paths:

    python format_slot.py plan examples/01-explicit-ordinary-counter/contract.json --output review.json
    python format_slot.py check examples/01-explicit-ordinary-counter/contract.json review.json
    python format_slot.py emit examples/01-explicit-ordinary-counter/contract.json review.json --output handoff.json
    python consume_java.py handoff.json --output java-proof.json

The example restores the original X Y Z binding order with the smallest allowed edit. The native tool actually calls String.format(Locale.ROOT,...) on the selected pattern and samples; it also checks the argument index sequence using a second, shadow string-only format with unique argument tags and unchanged index selectors.

Exit codes: plan 0 matches or repair, 2 hold, 1 invalid input/file error. Plan prints a receipt and only creates a ready receipt on success. An unresolved message holds the entire manifest. Check rederives the ready receipt (ignoring only JSON whitespace/key order); emit rechecks then creates the catalog JSON. Native consumer exits 0 only for verified text and shadow index sequence, 1 on native mismatch or invalid input. New files only. A shell redirect can overwrite existing data and interrupted writes can leave partial files.

## Contract example

    {
      "line_separator":"LF",
      "messages":[{
        "id":"notice",
        "old_pattern":"%s has %d",
        "candidate_pattern":"%d in %s",
        "old_args":["item","count"],
        "candidate_args":["item","count"],
        "samples":[{"id":"sample","values":{"item":"stock","count":4}}],
        "requirements":[
          {"target":"restore","old_ordinal":2,"match":"binding","allowed":["2"]},
          {"target":"restore","old_ordinal":1,"match":"binding","allowed":["1"]}
        ]
      }]
    }

- Supported consuming directives only: %s, %d, %x, %b and their explicitly indexed forms %1$s through %16$s (analogously d/x/b), or relative forms %<s, %<d, %<x, %<b. The bare %% and %n do not consume arguments or update ordinary/previous indices. No other flags, widths, precisions, date/time, uppercase, custom conversion or combined index/relative forms. Unsupported pattern syntax is rejected, not repaired.
- ordinary selector means no explicit index. previous means <. Strings "1" through "16" are one-based explicit indices. An ordinary directive uses the next ordinary index and increments that counter. An explicit/relative directive uses its referenced index but does not change the ordinary counter. Every successful consuming directive becomes the previous index. A missing argument or incompatible value yields a modeled Java exception. The old pattern must successfully render for all samples. A candidate may have these runtime errors and be repaired by changing selectors.
- old_args and candidate_args are ordered unique argument IDs, 0..16 each, and can differ. Each sample maps exactly the union of IDs to values. Values are JSON null → Java null, boolean → Boolean, signed 64-bit integer → Long, Unicode text (up to 64 code points, no lone surrogates) → String. %s renders these values in their general textual form; %b renders false for null/false and true otherwise; %d/%x accept Long or null, with negative Long hex represented as unsigned 64-bit bits. Locale.ROOT is fixed. line_separator is LF or CRLF and controls modeled %n; native actual platform newline must agree wherever %n occurs.
- requirements: exactly one per candidate consuming specifier, ordered, ignoring %%/%n. target restore maps to a one-based old consuming ordinal (old_ordinal required). protect compares against the candidate's current modeled observation for that position; free requires only successful formatting. Non-restore old_ordinal is null. A baseline exception stops all subsequent baseline observations, so a protect target at/after the first failed directive is unavailable and holds; a valid modeled prefix can be protected even if the overall candidate call would throw. The baseline is not a returned string when any error occurred.
- match argument compares logical argument ID; binding also requires the same conversion character; render compares each sample's per-directive rendered text. Literal translation text is not part of these target comparisons. Render-only equality may hide changed binding, and is flagged. Argument-only matching can permit conversion change already present in the candidate. The planner never alters conversions or literals.
- allowed is an explicit list of other approved selectors for each candidate occurrence. The current selector is always included. Empty list locks it. No inserting/removing/reordering occurrences. Each changed selector costs one regardless of how many sample renders change.
- Bounds: 1..64 messages, input patterns ≤4096 code points each; max64 consuming directives per pattern; 1..16 samples/message; total input pattern length ≤65536, total sum of (old + candidate consuming specifiers) × sample count ≤4096, total sample cells ≤8192. Repaired patterns may be up to4352 code points due to longer selectors. IDs 1..40 ASCII letters/digits/._-, initially alphanumeric and unique per scope. Receipt character ranges are zero-based Unicode code-point spans, not Java UTF-16 code units or byte offsets. Duplicate/unknown JSON keys, out-of-range data, unsupported syntax and incompatible old inputs are rejected. JSON size limit 24MB.

## Exact finite decision

At each consuming candidate directive, the pair (next ordinary argument index, previous consuming argument index) contains all indexing state. Try every allowed selector, reject missing/incompatible arguments and violations of the declared target. Two routes reaching the same pair before the next directive have identical future possibilities because remaining tokens and samples are fixed. Keep the lower accumulated change count, breaking ties deterministically by selector order ordinary, previous, 1, 2, ...16 (entire selector sequence lexicographically, not lexical string spelling). At completion take the best surviving path. Independent messages add costs. Thus the result is an exact minimum over the stated selector options, not a general template optimizer.

Receipt includes old/baseline/reviewed per-occurrence IDs, one-based argument index, conversion, ordinary counter before/after, previous index, sample rendered strings, baseline failure class/ordinal, targets, layer state counts and exact edits at original/revised code-point spans. Selected pattern is reconstructed using only the candidate's original literal/directive text plus selector replacements and parsed again for exact replay. No output when any message holds. The actual Java consumer reads the emitted JSON catalog and verifies text and argument-index shadow sequences. It checks the manifest observations, not whether the approved old target was appropriate; check against the original trusted contract.

## Scope and reproducibility

Only the declared finite samples and supported directives are proven. Render-only matches are explicitly weaker than identity; do not generalize them to every future data value. The Java shadow changes conversion letters to s to make supplied tag identities distinguishable while leaving selectors and nonconsuming directives unchanged; it complements actual native rendered text and exception verification, not introspection inside Formatter.

In a fresh extraction rename bundled examples before regeneration. Pure oracle needs only Python; full oracle/fixtures/guards also use installed JDK.

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py
    python -B tests/fixtures.py

36 synthetic cases, actual CLI handoff and JDK proof are included. No production catalog execution, runtime hooks, MessageFormat/ChoiceFormat, date/number locale rules beyond the restricted Locale.ROOT model, custom Java objects, arbitrary code execution, resource-bundle loading, or translator judgment. Actual native testing is on LF Linux/JDK 21; CRLF model tested independently, physical Windows behavior and operational integration unverified. Keep receipts as sensitive as the source data; all bundled content is synthetic.

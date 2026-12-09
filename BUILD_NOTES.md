# BUILD NOTES — How to Make Madam Moiselle Perfume

## Competition
- Slug: u-goldbars-how-to-make-madam-moiselle-perfume-4d7b2374 — "How to Make Madam Moiselle Perfume"
- Prize pool: $2.00 USDC
- Entry fee: none (entry_fee is null)
- Entries close: 2026-12-10 08:30 Beijing time
- Account: @rapid-condor-55-6261; payout wallet: BbQbnXA5kRimXdJEmwVPLQzE6fkuajitMrQDbMnd6sL2

## What was built
- `main.py` (Python 3.13, standard library only, no network) writes the text below to `/output/entry.txt` (locally to `$MAKEFUN_OUTPUT_DIR/entry.txt`). Before writing anything it runs the competition gate: the text must be valid UTF-8, non-blank, and at most 280 characters; a violation exits 1 with a clear message instead of leaving a bad file behind.
- Entry text (221 characters, limit 280):
  > Madam Moiselle: macerate bergamot, pink pepper and pear; blend rose, peony and jasmine over sandalwood, vanilla and white musk in perfumer's alcohol at 20%; rest four weeks, filter, bottle. Bright, floral, softly powdery.
- The submission flow refactored `main.py` into two helpers: `gate_error` checks the text against the gate and returns an error message or None, and `write_entry` writes the file with pathlib (atomic replace via a temp file, mode 0644) and reads it back to verify the contents match.
- LICENSE is MIT (SPDX header); `.makefun/owner.json` names the payout wallet above.
- README.md follows the requirements' readme_template (make.fun badges, referral code e1ep60xs).

## Local verification
- Ran locally with a temp directory standing in for /output: exit 0, output file contents match the text in the program exactly, 221 characters, mode 0644.
- After the refactor, re-ran and diffed the output against the pre-refactor output: byte-identical.

## Still to do (after the boss confirms)
- Push the GitHub repository, bundle the transcripts, run the kit check, submit the entry.
- No prize claimed; results are reported only, claiming waits for the boss.

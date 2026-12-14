# Where the two main smuggling analyses could be wrong

A one-page figure, dated 14 December 2026, on the weak points of two analyses of Nvidia chips smuggled into China:
Will DePue's "Checkpoint Forensics 2" (12 December 2026) and Epoch AI's central estimate of 0.66 million
H100-equivalents smuggled through 2025.

- The page: https://kevinnbass.github.io/chip-smuggling-analyses-limits/
- The same page as an image: [figure.png](figure.png) (2188 by 3000 pixels)

![The figure](figure.png)

## What it shows

**Will DePue: are the chips really in mainland China?** His post says "direct evidence of Blackwell clusters inside
mainland China". His report says "the names are not proof of location". Counted from his own evidence files:
121 Blackwell-class GPU IDs; 90 of them from one repository he attributes to Alibaba, which now
returns a 404 on GitHub; 48 of those beside a worker name that carries a region tag
(40 read as Ulanqab, 8 as Shanghai, under 3
cluster labels); 3 of those also named "NVIDIA L20D" in a second set of logs;
1 matched to a profiler file that reports a B300 ID; none confirmed by a site record or by the
operator. Between the logs and "mainland Blackwell clusters" stand three inferences (the logs are Alibaba's; "L20D"
means B300; `wlcb` and `sh` mean Ulanqab and Shanghai) and one thing his report says it has not shown (that these
machines trained a model).

**Epoch AI: is the number really 0.66 million?** Epoch's published code, run unchanged, gives
0.66 million (0.29 to 1.59). With the share of
smuggling that is ever detected held at 10% it gives 1.24 million, and at 80%,
0.40 million; both rates are the ends of Epoch's own range. Without the Megaspeed case it gives
0.55 million (Epoch's own code lets that case be anywhere from zero to 50,000 chips). The report's text, a footnote and the code state the detection and accuracy
assumptions differently (a small effect: 0.71 million with the footnote's detection range alone).

The page also says which way each analysis could be wrong, what would settle it, and what still stands.

## How the numbers were made

- **Left half.** Counts from the files in DePue's evidence packet (https://unemploymentlabs.com/checkpoint-forensics-2/evidence.zip, saved
  2026-12-14T12:42:35Z, sha256 `6849e6956b5f175ab38adde194381a47380b85b98400c0ca9f7cb436b1503d43`): `hardware/gpus.csv`, `hardware/worker-pairs.csv`,
  `hardware/names.json`, `hardware/profiles.csv`. GitHub answered 404 for the repository `bcacdwk/KernelSchema` on
  14 December 2026; the account `bcacdwk` still exists and is a user account.
- **Right half, the model rows.** Epoch's published script `scripts/v_diversion_and_resale.py`
  (github.com/epoch-research/ai-chip-counts) run unchanged, then with one input changed at a time. The variants are
  ours, not Epoch's.
- **Right half, the two customs rows.** Our count from Epoch's AI chip imports data, not a figure Epoch publishes:
  for China, through the fourth quarter of 2025, the B200, B300 and "H100/H800" rows of the by-country file, less
  Epoch's H800 sales. On the file of 12 November 2026 this is 1.04 million
  H100e; on the file of 9 December 2026, 0.89 million.
- All the numbers on the page are in [numbers.json](numbers.json).

## How it was checked

- Every quotation was found by script in a saved copy of its source. [quotations.tsv](quotations.tsv) lists all
  70 checked quotations with the address of each source and when it was saved; the page prints part of them.
- An independent checker, which did not write the page, went through 21 of its claims against the saved
  sources and supported 21. It was also given 3 false claims planted to test it, and
  rejected all 3.
- A second independent check read the final text and the 11 claims added or reworded after the first. It
  supported 11 of 11 and rejected all 3 planted false claims. Its reading of the final text found wording
  that overstated or mislabelled several points; those corrections were made before this page was published here.

## What this page has not done

- Nobody here has seen the original repository: GitHub was already answering 404 for it when this page was made. The page relies on DePue's
  mirror of it and on his evidence packet.
- Whether another archive holds the original repository was not established. Two lookups returned no answer.
- The page takes no position on whether DePue or Epoch is right. Its lede says both may be.

## Sources

- Will DePue, "Checkpoint Forensics 2: Mainland Blackwell Clusters, Disguised B300s, and Six Chinese AI Labs",
  12 December 2026: https://unemploymentlabs.com/checkpoint-forensics-2 ; its evidence packet (above); his post on X:
  https://x.com/willdepue/status/2131865781931753511 ; his report of 12 November 2026: https://unemploymentlabs.com/checkpoint-forensics
- Epoch AI, smuggling report, 29 April 2026: https://epoch.ai/publications/chip-smuggling ; its model code:
  https://github.com/epoch-research/ai-chip-counts ; its AI chip imports methodology:
  https://epoch.ai/data/ai-chip-imports-documentation/methodology
- Pilz and Khan, Center for Technology & Statecraft, 3 December 2026: https://techstatecraft.org/compute/
- Institute for Progress, verification repository:
  https://github.com/institute-for-progress/checkpoint-forensics-verification-public
- Keelung District Court, ruling 115 Sheng 900, 13 October 2026:
  https://judgment.judicial.gov.tw/FJUD/data.aspx?id=KLDM%2C115%2C%E8%81%B2%2C900%2C20261013%2C1&ot=in&ty=JD
- Senate Banking Committee hearing of 3 December 2026, a machine transcript, not the official record:
  https://longscribe.com/transcripts/jensen-huang-senate-banking-hearing-export-controls-december-3-2026

## Files

| File | What it is |
|---|---|
| `index.html` | The page |
| `figure.png` | The page as an image, 2188 by 3000 pixels |
| `numbers.json` | The counts and model results the page draws |
| `quotations.tsv` | Every checked quotation, its source's address and when it was saved |

I work on the [Vesuvius Challenge](https://scrollprize.org): reading Herculaneum scrolls that are still rolled up, from X-ray scans.

| | |
|---|---|
| [VOLUTA](https://andreashad04.github.io/voluta/) | Seven closed scrolls I unrolled, six of them with ink. You can see them to the same scale in your browser. |
| [KOLLEMA](https://huggingface.co/datasets/andreashad/kollema-windings) | The team's winding model v4 trained further on sheet counts and fibres marked by hand. At heights it never saw, two places on one sheet get different numbers in 5.3% of the pairs, with v4 in 9.7%. One command numbers the sheets anywhere in a scan. With it come 141 cubes with a number on every sheet and [1,073 random ones](https://andreashad04.github.io/kollema/) to train your own. |
| [MITOS](https://andreashad04.github.io/mitos/) | The papyrus fibres of six closed scrolls as lines in the scan. [One command](https://github.com/AndreasHad04/mitos) says which turn a segment lies on and where it goes over to another. |
| [PHYLLO](https://andreashad04.github.io/herculaneum-stacks/) | Flat blocks of stacked papyrus, opened sheet by sheet. |
| [KALAMOS](https://andreashad04.github.io/kalamos/) | Reads the ink on a flattened sheet with one command. It runs on a Mac too, and the weights are on [Hugging Face](https://huggingface.co/andreashad). |
| [TOMOS](https://andreashad04.github.io/tomos/) | Eight closed scrolls I rebuilt from the raw X-ray pictures with passhatk's [scrollrebuild](https://github.com/passhatk/scrollrebuild), a slice every half millimetre in your browser. |
| [HARMOS](https://github.com/AndreasHad04/vctomo-align) | Moves segments and labels from the old scans to the new ones. |

None of it is finished. The READMEs say how many faults I found and where.

Smaller things: [noise in the 9 µm scans](https://github.com/AndreasHad04/herculaneum-scan-noise), [single sheets from crumpled cores](https://github.com/AndreasHad04/herculaneum-core-peel), [ink detection on Apple Silicon](https://github.com/AndreasHad04/villa-apple-silicon). From another contest: [my entry to the ARC White-Box Estimation Challenge](https://github.com/AndreasHad04/arc-whitebox-estimation), 7th of 308 in the final re-run.

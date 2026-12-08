# Trap Timing Explorer — demo

A small demonstration of how two runs of a basin model are read at the scale of a trap. Two thermal models, cool and hot, move the time of charge against the time the trap took its shape. The page shows what follows: which uncertainty decides the answer in each case, and which check comes first.

Everything in it is a synthetic example. Every name, age and volume is invented and set by hand.

## What it is not

- Not a basin simulator. Nothing is computed from physics; the volumes are inputs, typed into `data/cells.csv`.
- Not a resource estimate and not a drilling recommendation.
- The gap between the two model runs is not a probability range. It is the difference between two assumptions.
- An overlap in time does not prove charge.

## What is in the package

| File | What it is |
|---|---|
| `index.html` | The demo. One file, no network, no installation. |
| `data/cells.csv` | Model fill by trap, level and scenario: oil (million bbl), gas (bcf), or a state without a number. |
| `data/events.csv` | Events on the time scale for each trap, level and scenario. |
| `data/checks.csv` | For each scenario: the deciding uncertainty, the first check, the two outcomes. |
| `README.md` | This file. |

The page was built from the three data files and carries a copy of them. It does not read them when it runs. The build script is not part of this package.

## One way to check it

1. Open `index.html` in a browser. A network connection is not needed.
2. Scroll to **Built-in checks**. The line must read **ALL 11 PASS**. The checks are recomputed every time the page opens.
3. In the trap card choose **Trap B**, then select **Lower sandstone**. The address now ends with `#s=1&c=B-3`. The panel must read: oil 110 million bbl, gas 20 bcf, and "20 of the 20 My of accumulation fall after the trap took its present shape".
4. Switch to **Scenario 2**. The same level must read: oil 20 million bbl, gas 15 bcf, and "5 of the 20 My". Under **What to check first** the check changes from seismic reprocessing to a geochemistry laboratory.
5. Compare these numbers with `data/cells.csv` (object `B`, interval `3`, scenarios `1` and `2`) and the ages with `data/events.csv`.

If step 2 shows a failed check, or the numbers in steps 3 to 5 differ, the copy is not the released one.

## How to read the page

- **Scenario buttons** switch between the cool and the hot thermal model. Only the window of accumulation differs between them.
- **The trap card** shows one trap at a time with its five levels. Oil and gas are kept apart, each on its own fixed scale; they are never added together.
- **A level without a number** says why: the model shows no fill, the model was not run, there are no data, the interval is absent, or it is not correlated. A zero from the model is a result; the other four are not zeros.
- **The panel** on the right shows the events for the selected level and how much of the accumulation came after the trap formed.
- **What to check first** names the deciding uncertainty in the shown scenario, the first check, and what each outcome changes.

Keyboard: the scenario buttons, the trap buttons and the levels can all be reached with Tab and activated with Enter or Space. The up and down arrows move between levels, the left and right arrows between the two traps. After a choice the focus stays on the same control.

## Limits

- Two traps, five levels, two scenarios. The example is small on purpose.
- One assumption of the example: the fault at the second trap can leak while it is active.
- The page was checked in Microsoft Edge on a laptop and in a 390 px wide frame. It was not checked on other browsers, on a real phone, with a screen reader, or in print.
- The geology of the example is plausible, not real. It should not be used as an analogue for any basin.

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) applies to these items only:

- the text of this `README.md`;
- the wording shown on the page of `index.html`: its headings, labels and explanations;
- the synthetic data files `data/cells.csv`, `data/events.csv` and `data/checks.csv`.

You may use and change them if you credit the source: Maxim Balagurov, Trap Timing Explorer demo (2026), balaguroff.com.

The licence does not apply to the code: the markup, scripts and styles of `index.html`. No licence is assigned to the code.

## Author

Maxim Balagurov, Senior Geologist · balaguroff.com
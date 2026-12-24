# Family Christmas Treasure Hunt

A self-contained, bilingual Dutch/Frisian family Christmas hunt.

See [SPEC.md](SPEC.md) for the agreed game flow, puzzle requirements, example codes, and remaining design decisions.

## Preview

Open `index.html` in a browser, or serve this folder locally:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Live website

After the GitHub Pages deployment completes:

- Player website: <https://hattumai.github.io/family-christmas-treasure-hunt/>
- Admin and printable clue sheets: <https://hattumai.github.io/family-christmas-treasure-hunt/?host=1>

The site is public. The admin view is a convenience, not access control; codes and answers in this static site are visible in the page source.

The four warm-up questions cover Christmas days, the word “Christmas” in Michael Bublé's Spotify recording, the household's total Christmas trees, and the sum of birth years. Put all digits from each answer together in question order, then enter the full code. A correct code hides the questions and reveals the shared code field and grouped location clues. Location clues tell players to look for an envelope containing each clue sheet. Sheet 1's access code reveals location 2; the Skittles access code reveals location 3; and the memory-sheet access code reveals the final-location riddle. The secret message on sheet 1 decodes to location 4 using letter mappings on sheets 2 and 3.

The host start-code default is still `4826`; change it under “Codes aanpassen” to match all digits from the four answers before playing. The code can contain up to 32 digits.

Each correct puzzle answer collects one star; the solved puzzle card collapses as its star travels upward while the page scrolls to the collection. The colour-memory game plays seven rounds of increasing length with a distinct tone for each colour; the seven-digit answer field appears after round 7, and the final sequence can be replayed while that field remains open. Complete the picture-matching game on printed clue sheet 4; its access code reveals only the website answer field. After all five stars are collected, the game UI gives way to a large Christmas greeting.

The host page and printable A4 sheets are available with `?host=1`. A Dutch Word document with all four clue sheets is included as [clue-sheets.docx](clue-sheets.docx).

The normal player page hides setup and print controls. On the host page, “Codes aanpassen” and “Verstopplekken aanpassen” let you configure codes and all four locations; the final location is encoded into the secret message on clue sheet 1. Settings are saved in that browser only and do not sync to other devices. Print the clue sheets again after changing settings. For consistent settings on all player devices, update the site's defaults and publish the site again. The memory-game code must be seven digits made from `4`, `2`, `8`, and `6`. The site is public, and its codes and answers are visible in the page source.

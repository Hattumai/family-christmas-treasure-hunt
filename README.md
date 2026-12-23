# Family Christmas Treasure Hunt

A self-contained, bilingual Dutch/Frisian prototype for the family Christmas hunt.

See [SPEC.md](SPEC.md) for the agreed game flow, puzzle requirements, current demo codes, and remaining design decisions.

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

The site is public. The admin view is a convenience, not access control; codes and answers in this static prototype are visible in the page source.

The four personal warm-up questions are the first puzzle. Entering their combined code hides the questions, then reveals the shared code field and grouped location clues. Sheet 1's access code reveals location 2; the Skittles access code reveals location 3; and the memory-sheet access code reveals the final-location riddle. The secret message on sheet 1 decodes to location 4 using letter mappings on sheets 2 and 3.

Each correct puzzle answer collects one star; the solved puzzle card collapses as its star travels upward while the page scrolls to the collection. The memory game now plays seven rounds of increasing length with a distinct tone for each colour; the seven-digit answer field appears after round 7, and the final sequence can be replayed while that field remains open. After all five stars are collected, the game UI gives way to a large Christmas greeting.

The host preview and printable A4 sheets are available with `?host=1`. A Dutch Word document with all four demo clue sheets is included as [clue-sheets-demo.docx](clue-sheets-demo.docx). Current location choices—hall coat rack, living-room bookcase, kitchen recipe books, and Christmas tree—are examples to replace before the real hunt.

The normal player page hides the code editor and A4 previews. For setup/printing, open the host view with `?host=1`, then use “Demo-codeoverzicht aanpassen” and “Bekijk het ontwerp van de vier A4-cluebladen”. Saved code changes persist in this browser and reload the page; the memory-game code must be seven digits made from `4`, `2`, `8`, and `6`. The reset button restores demo values. Printing gives each clue sheet its own A4 page. This is a static prototype: host mode hides codes from the normal page but is not a security boundary against inspecting the page source.

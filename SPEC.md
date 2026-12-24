# Family Christmas Treasure Hunt — Product Specification

## Purpose and audience

Build a festive, easy-to-use Christmas treasure hunt for family members roughly 28–80 years old. The hunt takes place in and around the house. Players use four hidden A4 clue sheets and a website to enter codes, reveal the next puzzle or location, and eventually reach a Christmas greeting or treasure.

The current website is a playable implementation. Example locations, puzzles, and codes are placeholders unless explicitly marked as a confirmed requirement below.

## Confirmed requirements

- The first puzzle uses these four family questions: how many Christmas days there are; how often “Christmas” occurs in Michael Bublé's Spotify recording of “It's Beginning to Look a Lot Like Christmas”; the total number of Christmas trees in the household; and the sum of all birth years. Players put all digits from each answer together in question order and enter the complete code in one field.
- After a correct start code, hide the warm-up questions and show the shared code field and grouped location clues.
- The website is in Dutch by default and offers a Frisian language toggle.
- Players enter clue-sheet access codes in the persistent shared code field. Do not reveal a puzzle before its own access code is entered. An access code reveals only its matching puzzle and never collects a star.
- Group the location clues together. Location 2 is hidden until the Sudoku access code; location 3 is hidden until the Skittles access code; the location-4 decoding hint is hidden until the colour-memory access code.
- Sudoku instructions belong on the printed A4 sheet. The online Sudoku panel should contain only the answer field and its feedback.
- The secret ciphertext itself is printed on sheet 1; it is not separately gated by another code. Its decoded message points to location 4. The complete letter mapping needed to decode it is split between sheets 2 and 3.
- Each puzzle's answer collects exactly its corresponding star. Answer entry can use the puzzle's answer field or the shared code field. A code must never solve multiple puzzles or collect multiple stars.
- After all five stars are collected, show: **“Fijne kerstdagen en heel veel liefs <3”**. Hide solved puzzle cards with a graceful animation, hide their answer fields, and hide the shared code form after all five stars are collected.
- Show clear feedback for correct, incorrect, and empty code submissions. Animate a collected star flying from the solved puzzle or shared code field to the collection while scrolling the page upward; respect `prefers-reduced-motion`.
- The final greeting is a large, festive view that hides most game content after the last star is collected.
- Make a host-facing overview of all codes and four hiding places easy to edit, and provide an overview/print preview of four individual A4 sheets. The final hiding place is encoded in the secret message on sheet 1; the complete substitution key is split across sheets 2 and 3.
- Keep the page responsive, legible, and accessible, with large controls and clear contrast. Do not deploy or publish the prototype unless explicitly requested.

## Game flow

1. **Warm-up:** Players discuss four personal questions and concatenate all digits from each answer in question order. A correct start code hides this section and reveals the shared code field and a grouped location-clue section.
2. **Sheet 1 — Sudoku:** Find the envelope with the first clue sheet at the hall coat rack. Enter its access code in the shared field. Reveal only the Sudoku card, its answer field, and location 2 (living-room bookcase).
3. **Sheet 2 — Skittles:** Find the envelope at location 2. Its access code reveals only the Skittles puzzle and location 3 (kitchen recipe books).
4. **Sheet 3 — Colour memory:** Find the envelope at location 3. Its access code reveals the memory game and a hint to decode sheet 1's message; that decoded message points to location 4, where sheet 4 is placed.
5. **Sheet 4 and meta clue:** Complete the matching game on the printed sheet and enter its answer code on the website. Then line up all four sheets and read the extra code across their upper edges. Enter it to collect the fifth star. The edge-code card appears after the four main puzzle answers are solved.
6. **Finish:** When the five answer codes have collected all five stars, show the final greeting.

The shared code field remains available after the warm-up for entering access codes and puzzle answer codes. Access codes reveal puzzle content; answer codes collect stars. Keep those two roles distinct in the UI and code validation.

## Puzzle and A4-sheet outline

| Sheet | Clue-sheet content | Website interaction | Current demo answer |
|---|---|---|---|
| 1. Sudoku | Sudoku with five differently coloured marked squares; answer instructions; the secret ciphertext; top-edge letter | Access code reveals the Sudoku answer field and second location | `CORAL YELLOW GREEN BLUE PURPLE` |
| 2. Skittles | Count the Skittles and determine their colour order; mapping fragment; top-edge letter | Access code reveals a colour-order answer field | `GREEN YELLOW ORANGE RED PURPLE` |
| 3. Colour memory | Explain the colour-to-number mapping; mapping fragment; top-edge letter | Access code reveals a seven-step colour-memory game and answer field | `4286482` |
| 4. Picture matching | Play the matching puzzle and read its answer order; top-edge letter | Access code reveals only a code-entry field; the game is on the printed sheet | `375` |
| Meta code | Read the four top-edge letters from sheets 1–4 in order | Enter the assembled code in the shared code field to collect the fifth star | `NOEL` |

The current Sudoku mockup is a unique 4×4 puzzle. Its five coloured cells are blank; players solve the grid, then enter their colour names in reading order. The Sudoku and Skittles answer fields accept Dutch, Frisian, and English colour names. The memory game uses four colours with distinct audio tones: coral = 4, blue = 2, green = 8, and gold = 6. It has seven rounds of lengths 1 through 7; each round is a new sequence, and the seven-digit answer field appears only after round 7. After completing round 7, players can replay the final sequence while the answer field remains open. The final round corresponds to the configured answer code. The printed matching game uses three pairs (star, bell, and Christmas tree), mapped to 3, 7, and 5 respectively; the website only accepts its resulting code.

The current ciphertext is `ALCA ELC SV AVFMQEBBZ`, which decodes to **“KIJK BIJ DE KERSTBOOM”** using the mapping fragments on sheets 2 and 3. The current edge letters are `N`, `O`, `E`, and `L`.

## Current demo defaults

All values below are examples for the prototype, not final hunt secrets. Access codes open puzzle content; answer codes collect the matching star.

| Purpose | Demo code |
|---|---|
| Warm-up start | `4826` |
| Sudoku access | `731` |
| Sudoku answer | `CORAL YELLOW GREEN BLUE PURPLE` |
| Skittles access | `582` |
| Skittles answer | `GREEN YELLOW ORANGE RED PURPLE` |
| Memory-game access | `419` |
| Memory-game answer | `4286482` |
| Matching-game access | `263` |
| Matching-game answer | `375` |
| Sheet-edge/meta answer | `NOEL` |

The host code editor validates formats and requires all codes to be distinct after normalization. Current formats are: 1–32 digits for the concatenated start code; three digits for each access code; letters and spaces for Sudoku and Skittles; seven digits from `4`, `2`, `8`, and `6` for memory; four letters for the meta answer; and three digits for picture matching.

## Host setup and player view

- The normal player page hides the code editor and A4 previews.
- Add `?host=1` to the URL to reveal the host code overview and printable A4 previews.
- Code and location edits are saved in the current browser's `localStorage`; reset controls restore the defaults. Settings do not sync to other devices.
- The default start code remains `4826`; replace it in host settings with all digits from the family answers concatenated in question order before play.
- Game progress is in-memory and resets on page reload; saved code settings remain.
- Host mode is a convenience, not security. A static page cannot prevent players from inspecting its source or browser storage.
- The A4 previews use the saved locations and generated cipher/mapping. Print the sheets again after changing locations.
- The Dutch DOCX `clue-sheets.docx` contains one A4 page per clue sheet as a static printable copy; use the host-page print preview for customized locations.

## Prototype implementation

- Dependency-free, static site implemented in `index.html`; no backend or build step.
- `README.md` documents how to preview the site locally.
- Keep the puzzle answers, codes, translations, and clue-sheet content easy to revise.

## Decisions still to make

- Set the host's start code to all digits from the four family-question answers concatenated in question order before play.
- Confirm real hiding places and exact location wording; the current defaults are the hall coat rack, living-room bookcase, kitchen recipe books, and Christmas tree.
- Decide whether to keep the 4×4 Sudoku or use a larger grid; finalize the marked-cell colours and reading order.
- Decide whether the Skittles are physical candies, pictured candies, or another prop, and write clues that determine their order.
- Confirm whether the four-colour memory game should remain (the prototype now uses four tones and seven increasing rounds) or change to nine colours.
- Finalize the picture-matching images and resulting code on the printable sheet.
- Finalize all access codes, puzzle answers, letter mappings, and the upper-edge code.
- Choose the actual Christmas treasure/surprise and the final handoff.
- Remove all demo answer hints from player-facing printouts and test the finished A4 sheets in print.

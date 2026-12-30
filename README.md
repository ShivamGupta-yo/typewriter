# Typewriter

A writing desk in the browser. A seafoam-green typewriter sits on a wooden table with a lamp, a clock, a radio, a cup of coffee, a plant, a stack of books and your letters in sealed envelopes.

Live page: https://shivamgupta-yo.github.io/typewriter/

## Writing

- Tap the typewriter (or **Write**) and it comes up to full screen.
- Keys press down, typebars strike the paper, the ribbon lifts and the carriage moves along each line. A bell rings near the right margin, and Enter or the lever returns the carriage.
- Lines wrap at 46 characters. Drag the paper or scroll to read earlier lines.
- **Read & edit** shows the whole note as plain text, with Copy, PDF and .txt.
- Tab moves to the next tab stop, and Ctrl+S saves straight away.

## Bold, italic and underline

- **Ctrl+B**, **Ctrl+I** and **Ctrl+U** switch bold, italic and underline on and off for what you type next. The B, I and U buttons at the top do the same, which is the way to use them on a phone.
- To style words you already typed, open **Read & edit**, select the words and press the same shortcut. Press it again to remove the style. This needs a keyboard.
- Bold is printed twice with a small offset, as typewriters did. Italic leans the letters. Underline draws a line under each character, spaces included.
- The styles show on the sheet and in the PDF. Copy and .txt give plain text.

## Finishing a letter

Press **Done** (or Escape, or the phone's back button). The sheet rolls up off the platen, the typewriter goes back to the table, the sheet is folded in three, slipped into an envelope, the flap closes and a red wax seal is pressed on. The envelope is then laid on the table. Tap an envelope to open the letter in the typewriter again.

## On the table

- **Lamp:** switches the light on and off.
- **Clock:** shows the time. Tap it for a 25-minute writing timer.
- **Radio:** tap once for Vividh Bharati, live from All India Radio. Tap again for soft rain, and once more to switch it off. The live stream needs an internet connection. If it can't be reached, the dial shows NO SIGNAL and offers a link to Akashvani's own player.
- **Books:** open the list of all letters, with search, PDF download and delete.

## Saving

Every key is saved in the browser's local storage on that device. Chrome allows about 5.2 million characters per site, which is roughly 2,700 letters of 300 words. A letter that uses bold, italic or underline stores one extra character per character, so it takes about twice the space. Clearing browsing data removes them, so use **Back up** now and then. The backup is a .json file with every letter and its dates, and **Restore** merges it back without duplicates. Restore also takes a plain .txt file as a new letter.

## Files

- `index.html`: the whole page. The Special Elite font is built in, so the PDF looks the same on any device.
- `FONT-LICENSE.txt`: licence for the Special Elite font (Apache License 2.0).

The UI fonts come from Google Fonts, and the PDF maker (jsPDF 2.5.1, MIT licence) loads from cdnjs the first time a PDF is made, so those two need an internet connection. Where a browser can't play the radio stream by itself, the page loads hls.js 1.5.20 (Apache License 2.0) from jsDelivr. The Vividh Bharati stream is the one All India Radio's own player at akashvani.gov.in uses.

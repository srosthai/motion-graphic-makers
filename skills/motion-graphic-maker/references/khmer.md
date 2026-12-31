# Khmer

## Script

- Write everyday spoken Khmer, not formal or book Khmer. Address the viewer as បង, unless the brand uses another form.
- For friendly marketing, this delivery style works as `instructions`: "Warm everyday conversational Khmer, like talking to a local shop owner. Friendly and lively."

## Pronunciation

- **Repetition sign (ៗ):** the voice can misread it. Send the repeated word in full, for example «ម្តង ម្តង», and keep «ម្តងៗ» on screen.
- **Brand names, web addresses and abbreviations:** ask how the user says them. Spell them by sound in the voice text and keep the correct form on screen.
- Give the user a list of words to check by ear.

## On-screen text

- Use a font with Khmer support, such as Noto Sans Khmer or Noto Serif Khmer. Put the font file in the project, so that the render does not depend on the computer's fonts. Both are free under the SIL Open Font License, from [Google Fonts](https://fonts.google.com/noto/specimen/Noto+Sans+Khmer). Copy an installed file, or ask before you download one.
- Allow more line height than for Latin text. Marks above and below the letters must not be cut off or touch the next line.
- Never split a word into letters for animation. Animate whole words or lines.
- Khmer does not use spaces between words. Check the word breaks from `get_word_timestamps` before you highlight words, and check every line break in the snapshots. If the breaks are wrong, highlight whole phrases.

These layout rules also apply to Thai, Lao and other complex scripts.

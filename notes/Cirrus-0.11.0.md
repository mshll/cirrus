
A new math engine, faster editing and search, and safer saves.

### Improved

- Math now runs on a new engine, Raqam. Editing the top line of a note with hundreds of math lines updates right away instead of taking seconds.
- Exporting all notes no longer freezes Cirrus while it works. Importing 2,000 text files is about 9 times faster.
- Replace All on 2,000 matches is more than 10 times faster.
- Typing in a long code block is much faster, and a long folded section opens and closes several times faster.
- The first search after opening Cirrus is faster in a large library, and so is Show Backlinks when many notes link to other notes.
- Renaming a note, or leaving one whose title changed, is faster in a large library.

### Fixed

- After a failed save, hiding Cirrus, switching notes, or quitting tries saving again. If text still can't be saved when you quit, Cirrus asks first and names the note, or says how many notes are affected.
- Quitting while the "Couldn't Save Note" alert is open no longer freezes Cirrus.
- If another device edits the note you are typing in right after a save fails, your latest typing is kept. If another device deletes it, your unsaved text goes to a copy named after it, like "Plan (conflict)", and Cirrus keeps trying if that copy can't be written.
- Export tells you when the latest text can't be saved or an image can't be read, instead of saying it worked.
- Cleaning up unused images no longer removes an image because its file name has pairs of parentheses or square brackets, like `photo(1)[2].png`.
- Lines like `now =` and currency lines keep updating after another device edits the open note.
- Totals and averages in KWD and OMR keep the third decimal place, and `15% tip on $80` gives the tip instead of repeating the bill.
- With Arabic number formats, decimals and currency totals work, and answers use Arabic digits.
- Subtracting inches from feet works: `6'2" - 3 in` is 5 feet 11 inches.


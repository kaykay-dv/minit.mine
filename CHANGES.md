0.8.3: Print links after the minutes
- When a printed note has links, the Links list now follows the minutes, after the TOPs. If there are no links, print stays as it was. The on-screen editor order is unchanged.

0.8.2: Separate participant badges
- Participants added with the @ picker, without commas, now appear as one badge per person. Clicking a recognized badge opens the person card. Unknown tokens still edit the participants field.

0.8.1: Edit people from participant badges
- Clicking a recognized participant badge opens the same person card as a mention in a TOP body. From that card the owner can change the name, initials, and email. Unknown participant tokens still edit the participants field.
- Renaming initials from that card keeps matching @mentions in the note, including the participants list, in sync.

0.8.0: Print full names and created time
- The print / PDF view writes recognized @mentions in TOP bodies and participants as each person's full name. Unknown @tokens stay as they are. The editor still shows @initials pills.
- Printed minutes include the note's created date and time from the stored created time, or the current time if none is stored. The meeting date stays in place.
- Done offers Draft email. It opens a mailto draft whose To line lists only participants who have an email on the note people list, skips participants with no address, uses the note title as the subject, and puts the minutes in the body. German: "E-Mail-Entwurf".

0.7.0: Semantic @-mentions for people
- A note can keep a people list with initials, full name, and optional email. Typing `@` in a TOP body or the participants field opens a short picker; choosing someone inserts `@` plus their initials.
- The picker can add a person. Clicking a mention shows the name, a mail link when the email is valid, and a copy-email action. Initials stay unique; renaming initials updates matching `@` mentions in the note.
- Sharing writes an optional `## People` section (`## Personen` in German) before the first TOP. Older share links without that section still open. Unknown `@tokens` stay plain text.

0.6.0: Merge added TOPs from a returned share
- Opening a share whose minute id already exists locally keeps the local minute and appends TOPs that were added in the incoming share. Existing local TOPs stay as they are.
- Each newly added TOP is marked with a small superscript "new" / "neu" on its title until Save. After Save the label is removed and the added TOP remains.
- The share still stays in memory until Save; a matching local minute is not overwritten before that.

0.5.0: Title focus and quiet fields while editing
- Creating a new minute focuses the note title, so you can name the meeting first.
- While a field is being edited (title, date, participants, TOP title, or TOP body), the other editable fields turn quiet grey. The field you are editing stays at full contrast. Colors return when editing ends.
- The Print checkbox is labeled "Keep note in local database." German: "Notiz in lokaler Datenbank behalten." Checking it keeps the note in the local database after printing; the checkbox stays off by default.


0.4.0: Keep notes locally when printing
- The Print dialog has a "Keep notes locally" checkbox, off by default.
- Checking it leaves the note in this browser after printing. If it stays unchecked, only the current note is removed from local storage after the print dialog closes. Cancelling Print leaves the note unchanged, and other notes in the library stay.

0.3.0: Share privacy
- Opening a share reads the fragment, then removes it from the address bar. The note stays in memory until Save; a reload in the same tab restores it from session storage, not from IndexedDB.
- Sharing copies the link and leaves the sharing tab on its previous URL. The warning dialog hides the raw link until asked, and the page sends no referrer.

0.2.2: App identifier minitmine
- Storage keys, the IndexedDB name, and the share Markdown comment now write `minitmine` instead of the older `zenminits` name.
- Existing notes, settings, theme, and share links that still use `zenminits` or `zenminutes` continue to open and are migrated on load. The share parser also accepts `zenedit`.

0.2.1: Version label links to the repository
- The muted version label in the minutes library is centered and links to the Git repository in a new tab.
- The label still reads the version from the HTML meta tag, stays visible when the library is open including the small-screen drawer, and stays hidden when printing.

0.2.0: Library version label
- The open minutes library, including the small-screen drawer, shows the current version as a muted label at the bottom, read from the HTML meta tag.
- The label stays out of the minutes and header, and is hidden when printing.

0.1.1: Cross-platform keyboard shortcut labels
- Shortcut hints in the editor now name Ctrl for Windows and Linux and Cmd for Mac, instead of Mac-only symbols.
- Existing shortcuts still accept Ctrl or Cmd on all three systems: add a TOP, add a link, copy a share link, undo, and redo.

0.1.0: Initial version
- Default theme is light when no saved choice is stored; saved light, dark, and sunset choices still apply. First paint no longer follows the OS dark preference.

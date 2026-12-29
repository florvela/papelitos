# papelitos

[Leer en español](README.es.md)

Digital sticky notes for writing a thesis: one color per paper, one idea per note, arranged on a wall until they tell a story.

**[Try it now in your browser](https://florvela.github.io/papelitos/)**: nothing to install, no account.

![The papelitos wall: colored sticky notes arranged in sections](docs/wall.png)

## Use it

Open [florvela.github.io/papelitos](https://florvela.github.io/papelitos/) and start. Your papers and notes stay in your browser there too.

Or keep your own copy, which works offline:

1. Go to [github.com/florvela/papelitos](https://github.com/florvela/papelitos), click **Code**, then **Download ZIP**.
2. Unzip it.
3. Double-click `index.html`.

It opens in your browser. There is nothing to install and no account to create.

## The method

I used to do this by hand while writing: I read a paper, highlighted what mattered, wrote it on sticky notes, and moved them around on a board until the story made sense. After that, writing was much easier. This is the same thing, made digital.

1. **Give each paper a color.** Pink for one, blue for the next, yellow for the one after.
2. **Read, and write one idea per note.** Put it in your own words or copy the exact quote, and note the paragraph it came from.
3. **Arrange the notes on the wall.** Group them into sections and reorder them until they tell a story.
4. **Write from the wall.** Read it as a draft, with every citation already next to its idea.

## What it does

- Read your PDFs in it. Drop one in, highlight a sentence, and the note makes itself: in that paper's color, with the page number. From the note you can jump back to the spot in the PDF.
- Each paper is a pad of notes in its own color. Click the pad to peel off a new one. Your own ideas go on white notes.
- Ideas and quotes look different (handwriting for your words, serif and quotation marks for the author's), so you don't copy someone by accident.
- Every note keeps its paper, where it came from (paragraph or page), and an optional private comment.
- New notes land in a loose tray. Drag them into sections when you know where they go. It also works with touch and with the keyboard.
- The draft view shows the wall as a document with citations and a reference list. Copy the text, download it as Markdown, or print it to PDF.
- Undo, for when you move or delete something you shouldn't have.
- English and Spanish.

## Where your data lives

In this browser, on this computer (`localStorage` for notes, IndexedDB for PDFs). Nothing is sent anywhere.

That also means that **if you clear your browser data, your notes are deleted.** Save backups often (menu, then **Save backup**). To move to another computer or browser, take the backup file with you and use **Open backup** there. The online version and a downloaded copy keep separate notes, so use a backup to move between them too. A backup holds your notes, your highlights and your PDFs in one `.papelitos` file, so it can be large. **Save backup without PDFs** makes a small one; the app then asks for each paper when you want to keep reading.

## FAQ

**Does it read PDFs?**
Yes, as long as the text can be selected. Scanned pages open, but there is no text to highlight. The page number is filled in for you; the paragraph number is up to you.

**Does it work with Zotero?**
It sits next to it. Keep Zotero for your library and use papelitos to think and order ideas. There is no import yet.

**Do I need internet?**
Only to open the online version or to download your copy. The downloaded copy works offline.

**Does it sync between devices?**
No. Use the backup file.

**Does it write my thesis?**
No. It helps you see the order of your argument. The writing is still yours.

**Which browsers?**
It is tested in Chrome. It is built to work in current Safari, Firefox and Edge too; if something breaks there, please open an issue.

## Contributing

Issues and pull requests are welcome, especially reports of where the method or the app got in your way. The whole app is a single `index.html` with inline CSS and JavaScript: nothing to install and no build step. The only third-party code is [PDF.js](https://mozilla.github.io/pdf.js/), embedded at the end of the file. Edit it, reload the page, done. Please keep it that way.

## License

[MIT](LICENSE). PDF.js is by Mozilla, under the [Apache License 2.0](licenses/PDFJS-LICENSE.txt).

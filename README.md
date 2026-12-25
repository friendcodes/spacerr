# Spacerr

Spacerr is a free tool that turns a past paper or a screenshot into a printable A4 worksheet with space to write your answers.

When you revise from a real exam paper, the questions are packed together and there is no room to work. Spacerr cuts the paper into single questions, keeps each diagram whole, and puts every question on an A4 page with a dotted grid, square grid, ruled lines or plain white space under it. You print the pages and do the questions there.

## Why it is free

Spacerr is 100% free. There is no premium plan, no account, no trial and no paywall. The whole tool is this one page. It exists to help students practise, and it will stay free.

## How it works

1. Open the app in your browser.
2. Drop in a pdf, or paste a screenshot.
3. Check the question slices. Click a question to split it. Drag the edges to crop. Click the box to turn a slice off or on.
4. Pick the paper style, then download the pdf or open it in a new tab.

Scanned papers and images are read with OCR, so photographed pages work too. Long scans are read with several OCR workers at the same time.

Large files are fine too. Spacerr reads the first 200 pages by default. For a bigger paper, type a range such as `51 to 120` or `201 to end` in the page range box.

Textbooks and revision guides work too. Spacerr skips pages that hold only text or worked examples, and it keeps the numbered questions. When a book restarts numbering at 1 for a new exercise, Spacerr starts a new question set there.

## Privacy

All work happens in your browser. Your files are not uploaded to a server. Nothing is saved or shared.

## Run it yourself

There is no build step. Open `index.html` in a browser, or serve the folder with any static web server:

```
python3 -m http.server 3000
```

The page loads these libraries from public CDNs: pdf.js, pdf-lib, fontkit and tesseract.js. It also loads fonts from Google Fonts. An internet connection is needed the first time the page opens.

## Files

- `index.html`: the complete app (page, styles and logic).

Made by Mayukhjit Chakraborty.

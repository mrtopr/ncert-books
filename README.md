# NCERT Books

> Hindi-medium NCERT textbooks for Classes 7–12, organized by subject and readable in the browser.

Static single-page portal (published with GitHub Pages at https://mrtopr.github.io/ncert-books/) that organizes NCERT Hindi-medium books for Classes 7–12 by subject with part-wise dropdowns and in-browser PDF viewing. `index.js` builds the class/subject menus and dark-mode toggle; `styles.css` styles the page; 44 PDF files live in `pdfs/`.

## Features

- Classes 7 to 12 Hindi-medium NCERT books
- Subject-wise grouping (History, Geography, Polity, Economics, etc.)
- Part-wise dropdown selection (e.g. History Part 1/2/3)
- Dark mode toggle
- "देखें" (View) button opens the selected book directly in a new browser tab
- Fully static, single-page layout suitable for GitHub Pages

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Static PDF files

## Project Structure

```text
pdfs/
  Economics - अर्थशास्त्र (कक्षा-9).pdf.pdf
  Economics - आर्थिक विकास की समझ  (कक्षा-10).pdf.pdf
  Geography - संसाधन और विकास  (कक्षा-8).pdf.pdf
  Geography - समकालीन भारत-1  (कक्षा-9).pdf.pdf
  Geography - समकालीन भारत-2  (कक्षा-10).pdf.pdf
  Geography - हमारा पर्यावरण   (कक्षा-7).pdf.pdf
  History - भारत और समकालीन विश्व-1  (कक्षा-9).pdf.pdf
  History - भारत और समकालीन विश्व-2  (कक्षा-10).pdf.pdf
  History - हमारे अतीत-II  (कक्षा-7).pdf.pdf
  History - हमारे अतीत-III  (कक्षा-8).pdf.pdf
  Polity - लोकतांत्रिक राजनीति-1  (कक्षा-9).pdf.pdf
  Polity - लोकतांत्रिक राजनीति-2  (कक्षा-10).pdf.pdf
  Polity - सामाजिक एवं राजनीतिकी जीवन  (कक्षा-8).pdf.pdf
  Polity - सामाजिक और राजनीतिक जीवन-II  (कक्षा-7).pdf.pdf
  Science - विज्ञान  (कक्षा-7).pdf.pdf
  Science - विज्ञान  (कक्षा-8).pdf.pdf
  Sociology-भारत में सामाजिक परिवर्तन एवं विकास - कक्षा-12.pdf.pdf
  Sociology-भारतीय समाज - कक्षा-12.pdf.pdf
  अर्थशास्त्र में सांख्यिकी    ( कक्षा-11 ).pdf.pdf
  गणित भाग-1 कक्षा-12.pdf.pdf
  गणित भाग-2 कक्षा-12.pdf.pdf
  जीव विज्ञान  ( कक्षा-11 ).pdf.pdf
  भारत का संविधान सिद्धांत और व्यवहार    ( कक्षा-11 ).pdf.pdf
  भारत भौतिक पर्यावरण    ( कक्षा-11 ).pdf.pdf
  भारत लोग और अर्थव्यवस्था (भूगोल) कक्षा-12.pdf.pdf
  भारतीय अर्थव्यवस्था का विकास   ( कक्षा-11 ).pdf.pdf
  भारतीय इतिहास के कुछ विषय भाग-2 कक्षा-12.pdf.pdf
  भारतीय इतिहास के कुछ विषय भाग-3 कक्षा-12.pdf.pdf
  भूगोल में प्रयोगात्मक कार्य भाग-1   ( कक्षा-11 ).pdf.pdf
  भूगोल में प्रयोगात्मक कार्य भाग-2 कक्षा-12.pdf.pdf
  भौतिक भूगोल के मूल सिद्धांत   ( कक्षा-11 ).pdf.pdf
  भौतिकी   भाग-1  ( कक्षा-11 ).pdf.pdf
  भौतिकी   भाग-2  ( कक्षा-11 ).pdf.pdf
  भौतिकी भाग-2 कक्षा-12.pdf.pdf
  मनोविज्ञान-Psychology   ( कक्षा-11 ).pdf.pdf
  मानव भूगोल के मूल सिद्धांत कक्षा-12.pdf.pdf
  रसायन विज्ञान  भाग-1  ( कक्षा-11 ).pdf.pdf
  रसायन विज्ञान  भाग-2  ( कक्षा-11 ).pdf.pdf
  राजनीति सिद्धांत    ( कक्षा-11 ).pdf.pdf
  विज्ञान   (कक्षा-10).pdf.pdf
  विज्ञान (कक्षा-9).pdf.pdf
  विश्व इतिहास के कुछ विषय   ( कक्षा-11 ).pdf.pdf
  व्यष्टि अर्थशास्त्र कक्षा-12.pdf.pdf
  समष्टि अर्थशास्त्र कक्षा-12.pdf.pdf
README.md
README.old.md
index.html
index.js
styles.css
```

## Getting Started

### Prerequisites

- A modern browser

### Installation

```bash
# No build step or dependencies
```

### Run

```bash
npx serve .
# or open index.html directly
# Live: https://mrtopr.github.io/ncert-books/
```

## Usage

- Open the site, choose a class, then pick a subject and part from the dropdown to view the PDF.
- PDFs live in `pdfs/` — keep filenames in sync with the entries in `index.js`.

## Notes

- Hindi medium only; PDFs are bundled locally in `pdfs/` (moved from the old `downloads/` folder).
- The original Hindi README is preserved as `README.old.md`.

## Links

- **Repository:** [https://github.com/mrtopr/ncert-books](https://github.com/mrtopr/ncert-books.git)
- **Category:** Web Apps
- Live site: https://mrtopr.github.io/ncert-books/

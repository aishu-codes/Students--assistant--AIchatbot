# Campus Assistant - AI study chatbot

A single-file AI chatbot for a college. It answers questions from the college documents, summarises notes, builds multiple-choice quizzes, and keeps track of exam and assignment deadlines.

Everything lives in one file, `index.html`. No server, no build step, nothing to install.

## The four modes

- **Ask** answers a question from the documents and shows which passages it used. If the documents do not cover the question it says so instead of guessing.
- **Summarise** writes a short set of bullets for one document or for all of them.
- **Quiz** builds five multiple-choice questions from a document. You can tap an answer and it scores you.
- **Deadlines** keeps a list of exam and assignment dates with the days remaining. It saves them in the browser, so they survive a refresh.

## Open it

Download `index.html` and open it in any browser, on a laptop or a phone. It works offline, except for the optional Gemini call described below.

## Optional: written answers with Gemini

Tap the gear icon in the header and paste a free Gemini API key from <https://aistudio.google.com/apikey>. The key is stored in your own browser and nowhere else. With a key, answers are written by Gemini from the passages it retrieved.

Without a key the page still works: it shows the closest passage from the documents instead of a generated answer, and says plainly that it is doing that.

## What is inside the file

- Four sample college documents, embedded as text
- A small TF-IDF search written in plain JavaScript
- The mascot, drawn as inline SVG, so there are no image files to load
- All styling inline, with no CDN links, fonts or images from the internet

## Screenshots

Desktop:
<img width="2560" height="1800" alt="desktop-941ea7c9" src="https://github.com/user-attachments/assets/e81f648a-00ba-47b5-b1f1-65963b5810c0" />




Phone:

<img width="780" height="1688" alt="mobile-d23755b6" src="https://github.com/user-attachments/assets/fb598d7c-9639-4e9a-95ed-ac443dab7fb7" />



video:

https://github.com/user-attachments/assets/487137e6-87cb-46f6-bc4a-bb0b6f1f5eaf




## Note

The four documents are samples written for the demo. Replace the embedded text with your own college's documents to use it for real.

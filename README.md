# The Red Pen — القلم الأحمر

**Turn a corrected exam paper into a diagnosis of what actually cost you marks.**

Built solo for **Ryze Hacks 2026** (Undergraduate division) by Mostafa Elafify.

Live demo: **https://mostafa-elafify.github.io/the-red-pen/**

---

## The problem

A student gets a paper back with red marks and a number at the top. What they almost never get is the *reason*: was that mark lost because the concept was wrong, because of a slip under time pressure, because the answer was left unfinished, or because the question itself was misread? Teachers with 60 students do not have time to write that for everyone, and "study harder" is not feedback.

## What it does

1. **Bring the paper.** Drop a photo of a corrected exam page (or use the built-in synthetic sample paper).
2. **Check what was read.** Every question, the student's answer and the marks lost appear as editable rows with a confidence badge. The app does not guess handwriting and present it as fact — whatever it read, the student confirms or fixes before anything else happens.
3. **Diagnose.** Each question that lost marks is classified into one of five causes: wrong concept, slip/arithmetic, incomplete answer, misread question, not studied. Marks are aggregated per cause, so the student sees that (for example) 9 of 14 lost marks came from one cause.
4. **Practice the weak spot.** Five short questions generated on the weakest causes.
5. **Share card.** A 1080×1080 card with the headline ("I lost 14 of 20 marks — biggest cause: incomplete answer"), downloadable as a PNG.

## Honesty by design

- Every cause is labelled a **likely** cause with a confidence badge, and the student can change it from a dropdown. A confident wrong diagnosis would be worse than none.
- The demo uses a **synthetic sample paper** (fake student name, fake marks), and the app says so on screen.
- If the model is unreachable, the app says the diagnosis ran on **local rules** instead of silently pretending it was AI.
- Images are processed in the browser. Nothing is uploaded to a server; there is no backend, no analytics and no tracking.
- No API keys or secrets in this repository.

## How it works

- One static page: `index.html` (HTML + CSS + JS inlined, no build step, no dependencies).
- The diagnosis call goes to a free, key-less text endpoint (Pollinations) with a strict-JSON prompt; the response is parsed defensively and validated against the five allowed causes and the item indexes.
- If the call fails, a local rule-based classifier runs and the UI says so.
- Share card is drawn on a `<canvas>` and downloaded client-side.

## Limitations (stated, not hidden)

- **Handwriting is not read automatically.** For a real photo the student types the questions and marks. Printed-text OCR is the next step.
- The model is a free shared endpoint, so availability varies; the retry button re-runs the AI pass.
- The cause taxonomy is deliberately small. It is a starting point for a conversation with the student, not a verdict.

## AI disclosure

Built with heavy AI assistance (Claude via Instinct): the concept, the code, the copy and the debugging were produced together with an AI assistant, under the author's direction and review. The AI also generates the diagnosis at runtime. This is disclosed here and on the Devpost submission, as the Ryze Hacks rules require.

## Run it

Open `index.html` in any modern browser, or visit the live demo link above. Nothing to install.

## Roadmap

- Arabic + English handwriting OCR with a per-field confidence score that feeds the review step.
- Per-concept mastery tracking across several papers.
- Teacher view: a class heatmap of causes with no student names attached.

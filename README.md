# ned-maths-practice-portal
A self-contained, client-side interactive examination portal built with modern CSS and native JavaScript. Features live LaTeX rendering via MathJax, dynamic tracking/navigation grids, full session shuffling, and real-time evaluation logic for engineering entry test preparation.
# NED Mathematics Entry Test Practice Portal

An advanced, client-side interactive test portal engineered to deliver randomized practice exams using actual test data sets. Built strictly using vanilla technologies (`HTML5`, `CSS3`, and native `ES5+ JavaScript`), this platform provides a high-fidelity examination simulator with dynamic grading capabilities.

## 🚀 Live Demo
You can experience the interactive interface live directly via GitHub Pages:
👉 **`https://your-github-username.github.io/ned-entry-test-portal/`** *(Enable this under repository Settings -> Pages)*

---

## ✨ Features

* **Live Math Notation Rendering:** Deeply integrated with **MathJax 3** utilizing SVG configurations to flawlessly translate complex embedded math derivations `\(\)` and `\[\]` on the fly.
* **Modern Aesthetic Interface:** Dark-mode design system using custom CSS properties (variables), high-contrast grading states, responsive fluid sizing (`clamp`), layout flexing, and smooth hardware-accelerated viewport transitions.
* **Comprehensive Tracking & Filtering:** Features a real-time progress layout tracking accuracy, time elapsed, and completed sets, backed by a global visual "Question Navigator" grid.
* **Dataset Segmentation & Randomization:** Allows test candidates to spin up custom sets (e.g., specific papers or pooled aggregations) which are completely shuffled using custom algorithmic distribution routines on every single initialization.
* **Post-Exam Review Engine:** Provides an advanced category filtering layer (`All`, `Correct`, `Wrong`, `Skipped`) with instant color-coded visual indicator blocks for quick review.

---

## 🛠️ Architecture & Technical Profile

* **Frontend Engine:** Semantic native HTML5 / Component structures
* **Design Pattern:** Pure Vanilla CSS Architecture using high-performance animations, fluid responsive design blocks, and modern backdrop-filtering layout effects.
* **Logic Design:** Object-free, highly lightweight structural script execution using strict closure patterns (`IIFE`), decoupled algorithmic state machines, and native async external dependencies.
* **Dependency Layer:** 
  * Google Fonts Engine (`Playfair Display`, `DM Sans`, `DM Mono`)
  * MathJax CDN Delivery (`tex-svg.js`)

---

## 📖 Deployment Instructions

Since this application is built perfectly self-contained without a compiled node backend layer, it can be hosted instantly anywhere:

1. **Clone the project repository:**
```bash
   git clone [https://github.com/your-github-username/ned-entry-test-portal.git](https://github.com/your-github-username/ned-entry-test-portal.git)

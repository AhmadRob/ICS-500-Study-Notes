# ICS 500 · Research Methods & Experiments Design — Study Notes

> **Outdated.** The new guide is [Research.guide](https://ahmadrob.github.io/research-guide/) (repo [research-guide](https://github.com/AhmadRob/research-guide)): all modules 1–9, the solved midterm, practice and a glossary.

Study notes for **ICS 500 (Research Methods & Experiments Design)** at **KFUPM**, taught by **Dr. Moataz Ahmed**.
They cover Modules 1–5 of the course slides (RM&ED-01 to RM&ED-05).

These are full notes, not a cheat sheet. The professor wants students to understand **the logic behind each equation** and **how to read data in tables**, so the notes are built around those two skills.

**Live site:** https://ahmadrob.github.io/ICS-500-Study-Notes/
**PDF version:** [`ICS500-Study-Notes.pdf`](ICS500-Study-Notes.pdf)

---

## What is inside

| Module | Topic | Main ideas |
|---|---|---|
| 0 | How to use the notes | The five-step method for reading any data table |
| 1 | Introduction | Experimental CS, model vs theory vs hypothesis, the four threats to validity |
| 2 | Literature Review | Conventional review vs SLR, review protocol, search strings, PRISMA, authorship, plagiarism |
| 3a | Summarizing Data: Means | Mean, median, mode; arithmetic vs harmonic vs geometric mean; the normalization trap |
| 3b | Variability | Variance, s, COV, mean absolute deviation, quartiles, SIQR, skewness, box plots |
| 3c | Distributions | Histograms and bin size, quantile plots, Q–Q plots, scatter plots |
| 4 | Errors & Confidence Intervals | Systematic vs random error, CIs with z and t, the CLT, sample size, proportions |
| 5 | Comparing Alternatives | Hypothesis tests, p-values, paired and unpaired t-tests, Wilcoxon rank-sum, one-factor ANOVA, contrasts |
| 6 | Final Review | Which test to use when, a formula sheet, critical values, 12 exam traps, an answer template |

Every topic uses four kinds of boxes:

- **Why?** — the justification for a rule, a choice or a conclusion.
- **Reading the equation** — each symbol explained, plus what happens to the result when one input goes up or down.
- **How to read the table** — a step-by-step walkthrough of a data table from the slides, ending in a one-sentence conclusion.
- **Exam trap** — a common mistake, or a place where a slide uses a shortcut or has a typo.

## Website features

- **21 charts** that explain concepts visually: outliers and the median, the geometric-mean paradox, histogram bin size, Q–Q plot shapes, CI coverage, t vs z, Type I and Type II errors, ANOVA effects and errors, and more.
- **Flashcards** — 41 cards, filtered by module. Cards you mark as known are saved in your browser only.
- **CI and t-test calculator** — paste numbers to get the mean, median, s, quartiles, SIQR and a confidence interval. Add a second data set to compare two systems (paired or unpaired, Smith–Satterthwaite). Buttons load the slide examples.
- **13 practice questions** with full answers and justifications.
- Light and dark mode, and a layout that works on phones.

## Checked against the slides

All numerical examples in the slides were recomputed. Where a slide differs from the correct value, the notes say so in an **Exam trap** box. For example:

- **Geometric-mean example:** System 3’s total time is 66,708, not 66,798.
- **Sample-size example:** the formula is written with z, but the value used (1.895) is a t value with 7 degrees of freedom. With z = 1.645 you would need about 161 runs instead of 213.
- **Unpaired t-test example:** the t value used (1.782) has 12 degrees of freedom, not 13. The conclusion does not change.
- **PRISMA diagram:** the counts only add up if the 10 papers found by snowballing are left out.

## Files

```
ICS-500-Study-Notes/
├── index.html               # the website (single page, no build step)
├── eq/                      # equations rendered as SVG images
├── charts/                  # the 21 charts as SVG images
├── ICS500-Study-Notes.pdf   # the same notes as a printable PDF (48 pages)
└── README.md
```

The site is plain HTML, CSS and JavaScript, with no framework and no build step. Fonts (Inter and JetBrains Mono) load from Google Fonts.

## Run it locally

Open `index.html` in a browser. Or serve the folder:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Publish on GitHub Pages

1. Push this folder to a repository named `ICS-500-Study-Notes`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. The site appears at `https://ahmadrob.github.io/ICS-500-Study-Notes/` after a minute or two.

## Sources

The notes follow Dr. Moataz Ahmed’s ICS 500 slides, which are adapted from:

- S. Easterbrook (2012), S. Setia (GMU), and D. E. Perry — research methods lectures
- B. Kitchenham and S. Charters (2007), *Guidelines for Performing Systematic Literature Reviews in Software Engineering*, EBSE 2007-001
- N. Alturayeif, H. Luqman and M. Ahmed (2023), “A systematic review of machine learning techniques for stance detection and its applications”, *Neural Computing and Applications*
- D. J. Lilja, *Measuring Computer Performance: A Practitioner’s Guide*
- R. Jain, *The Art of Computer Systems Performance Analysis*
- D. C. Montgomery, *Design and Analysis of Experiments*
- D. Feitelson (2006), “Experimental Computer Science: The Need for a Cultural Change”

## Related

- [SWE 539 Exam Kit](https://ahmadrob.github.io/SWE-539-Exam-Kit/) — notes for SWE 539 in the same style.

## Disclaimer

These are personal study notes made by a student. They are not official course material. If the notes and the slides disagree, check with the instructor.

---

Prepared by **Ahmed Abu Alrob**, PhD student in Computer Science (Software Engineering), KFUPM.

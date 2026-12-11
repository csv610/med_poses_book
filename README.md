# Medical Positions: Common Uses in Procedures and Surgery

An illustrated educational article describing common patient positions used in examinations, procedures, and surgery. It summarizes typical uses and key positioning considerations, including pressure and nerve protection, airway access, ventilation, circulation, and patient stability.

> **Clinical disclaimer:** This material is for education only. It is not a substitute for clinical judgment, professional training, or current institutional perioperative protocols. Positioning decisions should be made by the qualified care team for the individual patient and procedure.

## Contents

- [`medical_poses_article.tex`](medical_poses_article.tex) — LaTeX source for the article.
- Position-specific folders — PNG illustrations included by the article, plus image-generation prompts where available.
- [`ArmsDownConcorde/`](ArmsDownConcorde/) — an additional illustration that is not currently referenced in the article.
- `medical_poses_article.pdf` — generated PDF output (ignored by Git).

The article covers beach-chair, Fowler, prone, supine, Wilson-frame, jackknife, lateral decubitus, kidney, lithotomy, Lloyd–Davies, Trendelenburg, reverse Trendelenburg, fracture-table, knee-chest, knee-elbow, Sims, and recovery positions. It also includes general safety principles and selected references.

## Build the PDF

Install a LaTeX distribution that provides `pdflatex` and the packages used by the source, including `geometry`, `lmodern`, `microtype`, `enumitem`, `graphicx`, `hyperref`, and `xcolor`.

From the repository root, compile twice so references and the table of contents are resolved:

```sh
pdflatex -interaction=nonstopmode -halt-on-error medical_poses_article.tex
pdflatex -interaction=nonstopmode -halt-on-error medical_poses_article.tex
```

The output is `medical_poses_article.pdf` in the repository root. Auxiliary LaTeX files and PDFs are excluded from version control by `.gitignore`.

## Updating the article

Keep each image path in `medical_poses_article.tex` relative to the repository root, and preserve the capitalization of folder and file names. When adding a position, add its illustration, a subsection using `\posefigure`, and accurate educational text. Review clinical statements and references against current authoritative guidance before publication.

Image-generation prompt files document prompts for some illustrations. They describe how images were requested and should not be treated as clinical validation of the depicted setup.

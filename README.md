# Harvard resume template in LaTeX

A one-page LaTeX resume in the format of Harvard's career office guides. The name and section headings are centred, organisations are in capitals, and the page is set in Times. It suits students and new graduates, and is often used for business, finance and consulting jobs.

**This is not an official Harvard template.** We wrote it from scratch and are not affiliated with Harvard University. You don't need to be at Harvard to use it.

| Business or finance student | Software, new graduate |
|:---:|:---:|
| <a href="resume.pdf"><img src="preview.webp" alt="Resume in the Harvard format" width="380"></a> | <a href="software.pdf"><img src="software.webp" alt="Resume in the Harvard format, software version" width="380"></a> |
| Education, experience, leadership, skills and interests | Education, internships, projects, skills |
| [![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/harvard-latex-resume-template/main/resume.tex) | [![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/harvard-latex-resume-template/main/software.tex) |
| [resume.tex](resume.tex) · [PDF](resume.pdf) | [software.tex](software.tex) · [PDF](software.pdf) |

## Use it

- **On Overleaf:** the buttons above open a copy in your own Overleaf account.
- **On your computer:** with TeX Live, MiKTeX or MacTeX:

  ```bash
  git clone https://github.com/The-Latex-Lab/harvard-latex-resume-template.git
  cd harvard-latex-resume-template
  pdflatex resume.tex
  ```

- **Without LaTeX:** [fill in a form](https://thelatexlab.com/latex-resume/harvard-latex-resume-template/) on our site and download the PDF. What you type stays in your browser.

## Change it

**Your name and contact details.** They are in the `center` block, just below `\begin{document}`. Each contact detail sits in its own `\mbox{...}`.

**Add a job.** Copy this into the Experience section, between `\begin{tllblock}` and `\end{tllblock}`:

```latex
\vspace{\tllentrygap}
\tllentry{COMPANY}{City}{Your role}{Jan 2025 -- Present}
\begin{tllbullets}
  \item What you did, and the result
\end{tllbullets}
```

**Add a section.** Copy this in before any `\section` line:

```latex
\section{Projects}
\begin{tllblock}
\tllentry{PROJECT NAME}{2025}{}{}
\begin{tllbullets}
  \item What it does, and who uses it
\end{tllbullets}
\end{tllblock}
```

**Left-aligned headings.** In the `\titleformat{\section}` line, delete `\centering`.

**Fit more, or less, on the page.** Change the margin in `\newgeometry{margin=0.5in}`, and the space between jobs in `\setlength{\tllentrygap}{4pt}`.

**A4 paper.** Replace both `letterpaper` options near the top with `a4paper`.

## Good to know

- Applicant tracking systems (ATS) read the text of your PDF. This one is a single column of real text, with no tables, text boxes or text drawn as pictures.
- One file and common packages only (`geometry`, `titlesec`, `enumitem`, `hyperref`, `lmodern`), so there is no class file to install.
- Compile it with pdfLaTeX. A small install such as TinyTeX may not have the Times font (TeX Gyre Termes). Add it with `tlmgr install tex-gyre`.
- If your resume is longer than a page, it continues on the next one.
- John Doe and the details in the examples are placeholders.

## More templates

- [MIT resume template](https://github.com/The-Latex-Lab/mit-latex-resume-template), with section names on the left
- [Software engineer resume template](https://github.com/The-Latex-Lab/software-engineer-latex-resume-template) and [data scientist resume template](https://github.com/The-Latex-Lab/data-scientist-latex-resume-template)
- [Academic CV template](https://github.com/The-Latex-Lab/academic-latex-cv-template), for PhD students, postdocs and faculty
- [LaTeX resume builder](https://github.com/The-Latex-Lab/latex-resume-builder): all our templates, with the code of the online editor

## Licence

MIT licence ([LICENSE](LICENSE)). Made by [TheLaTeXLab](https://thelatexlab.com/). The licence doesn't cover our name or logo, or Harvard's name ([TRADEMARKS.md](TRADEMARKS.md)).

Found a problem? [Open an issue](https://github.com/The-Latex-Lab/harvard-latex-resume-template/issues) with the smallest `.tex` file that shows it, and made-up details.

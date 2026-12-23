# University attendance sheet

A [single LaTeX file](attendance_list.tex) generates a Bulgarian sign-in sheet for university classes. The default layout fits **88 student entries on five A4 pages**. Each page repeats the columns for student ID, name and signature.

The first page also has space for the course, year of study, date, room, start and end times, and instructor. The template sets the degree programme to Software Engineering.

## Build the PDF

**Overleaf** — Upload `attendance_list.tex`, select pdfLaTeX and compile.

**Local build** — Use pdfLaTeX with Bulgarian Babel support and T2A Cyrillic fonts. On Debian or Ubuntu, install `texlive-latex-recommended`, `texlive-lang-cyrillic` and `cm-super`. Run both passes from the repository root so `longtable` can resolve the column widths.

```sh
pdflatex -interaction=nonstopmode -halt-on-error attendance_list.tex
pdflatex -interaction=nonstopmode -halt-on-error attendance_list.tex
```

**Tectonic** — Install the Liberation Serif family (on Debian or Ubuntu, `fonts-liberation`) and run `tectonic attendance_list.tex`. The Unicode engine loads the Cyrillic glyphs directly with `fontspec`.

**XeLaTeX** — With Liberation Serif installed, run `xelatex -halt-on-error attendance_list.tex` twice. If `bulgarian.ldf` is missing, the template uses Babel’s `babel-bg.ini` locale on Unicode engines.

Open `attendance_list.pdf` and select A4 when printing.

## Adapt the form

| Setting in [attendance_list.tex](attendance_list.tex) | What to change |
| --- | --- |
| `\c__att_rows_int` | Replace `88` with the number of students. |
| `\attendanceTitle` | Update the degree programme and session details. |
| `\attendanceHeader` | Rename the three columns. |

For a class of 30, replace the existing row-count declaration with the following line.

```tex
\int_const:Nn \c__att_rows_int {30}
```

LaTeX generates the rows and chooses the page breaks. The [build workflow](.github/workflows/verify.yml) runs both passes and checks that the PDF is nonempty on each push and pull request.

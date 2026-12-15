# Attendance list

A printable A4 sign-in sheet for university classes. The Bulgarian form includes space for the course, year of study, date, room, times and instructor. Each student enters their faculty number, name and signature.

[Open the LaTeX source](attendance_list.tex)

## Build

Use pdfLaTeX with Bulgarian Babel support and T2A Cyrillic fonts. On Debian or Ubuntu, the relevant packages are `texlive-latex-recommended`, `texlive-lang-cyrillic` and `cm-super`. For Overleaf, upload the source and select pdfLaTeX.

Run these commands from the repository root. The second pass lets `longtable` settle the column widths.

```sh
pdflatex -halt-on-error attendance_list.tex
pdflatex -halt-on-error attendance_list.tex
```

Open `attendance_list.pdf`. The default form has 88 blank rows on five A4 pages. The column headings repeat on every page.

## Customize

Change the row count in [attendance_list.tex](attendance_list.tex) to a positive integer.

```tex
\int_const:Nn \c__att_rows_int {88}
```

Edit `\attendanceTitle` for the degree program and session details. Edit `\attendanceHeader` for the column labels. Row generation and page breaks are automatic.

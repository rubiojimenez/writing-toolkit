# Writing Toolkit

Curated collection of LaTeX templates and document-building utilities for **streamlining writing**.

I wrote these tools for my own use and I refine them as I go. 
While the current focus is on scientific writing, I expect the repository to evolve into a more general writing toolkit over time.

## A modular writing architecture

For my LaTeX documents, I have adopted a modular preamble separating packages, macros and configuration:

```text
preamble/
├── packages.tex
├── macros.tex
└── config.tex
```

This makes templates easier to use and maintain. 
I am gradually migrating older templates to this structure.

## Templates

The document types covered are

- journal articles;
- referee responses;
- technical notes;
- conference abstracts;
- abstract collections;
- talks;
- research proposals; and
- cover letters.

For each document, both

```text
main.tex
main.pdf
```

are provided for a quick preview.

I use the Libertinus typeface together with the corresponding Libertinus math font in most templates.
For proposals and cover letters, I switch to sans serif to make them easier to read.
Talks use the Argüelles Beamer theme, with Alegreya Sans for text and AMS Euler for equations.

The templates are also covered by the [GPL-3.0 licence](LICENSE), but the content of any document written with them belongs to its author.

## Command-line utilities

Helper scripts are provided for automating repetitive tasks:

`buildtex`: A wrapper around the standard LaTeX toolchain supporting

- PDF compilation with BibTeX, including bibunits;
- generation of files for arXiv submission;
- project cleanup; and
- standard compilation while retaining intermediate files.

`builddown`: Converts Markdown documents into PDF using Pandoc and XeLaTeX.

`gitush`: A wrapper around

```bash
git add .
git commit -m "<message>"
git push
```

It is intended for quick commits where all current changes are staged together.

`sortbib`: Sorts BibTeX databases alphabetically by entry key and orders the fields likewise within each entry.

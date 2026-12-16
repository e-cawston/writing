# Literature review citation pass

## Scope

- Deduplicate `references.bib`, preserving the existing entry for any key already cited in the review.
- Review the chapter text in `sections/` and add citations to claims supported by the saved papers in `papers/`.
- Use `\citep{}`/`\citet{}` consistently with the existing natbib conventions. Keep multiple plausible sources together; use an empty citation only when no source can be identified.

## Verification

- Check for duplicate BibTeX keys and unresolved citation keys.
- Build `main.tex` with the project's pdfLaTeX/BibTeX workflow.

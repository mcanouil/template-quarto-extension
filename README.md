# template-quarto-extension

The files that every Quarto extension repository shares.
It is a template for the files around an extension, and it holds no extension of its own.

## What it contains

- `LICENSE`, `CITATION.cff`, `CHANGELOG.md`, `.gitignore` and `.quartoignore`.
- Issue forms and discussion forms in `.github/`.
- `.github/dependabot.yml`, which keeps the GitHub Actions of the repository up to date.
- `.github/workflows/release.yml`, which calls the reusable release workflow of [`quarto-workflows`](https://github.com/mcanouil/quarto-workflows).
- `.github/workflows/lock-closed.yml`, which locks closed threads after a week of silence.
- `.github/labels.yml`, the label set: one `Type` label for each conventional commit type, and `Priority`, `Difficulty` and `Status` labels.

## What it does not contain

The extension itself is missing: there is no `_extensions/` folder, no `example.qmd` and no `template.qmd`.
A tool of the author's, `create-extension.sh`, adds them for the chosen extension type.
Without that tool, create the extension with `quarto create extension` after you use the template.

## Placeholders

Some files hold placeholders between double percent signs, such as `%%repo%%` and `%%author%%`.
Replace each one after you create a repository from the template.
`LICENSE` and `CITATION.cff` carry the author, the year and the release date.
`.github/FUNDING.yml` has an empty `github:` line for your sponsors page.

## Labels

`.github/labels.yml` lists the labels, but GitHub does not apply a file of labels by itself.
Create them with the GitHub CLI, for example:

```bash
yq -o=json '.' .github/labels.yml |
  jq -r '.[] | [.name, .color, .description] | @tsv' |
  while IFS=$'\t' read -r name color description; do
    gh label create "${name}" --color "${color}" --description "${description}" --force
  done
```

## Licence

[MIT](https://github.com/mcanouil/template-quarto-extension?tab=MIT-1-ov-file#readme).

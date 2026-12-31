# PDFluent Homebrew tap

```bash
brew tap pdfluent/tap

# The command-line tool
brew install pdfluent

# The desktop editor
brew install --cask pdfluent-editor
```

- `pdfluent` builds the [`pdfluent-cli`](https://crates.io/crates/pdfluent-cli) crate from source and installs the `pdfluent` binary.
- `pdfluent-editor` installs the PDFluent desktop editor from https://pdfluent.com/download.

Licence: the PDFluent editor is MIT, and so are the SDK and CLI from 1.6.0. The `pdfluent` formula still builds CLI 1.4.0, which keeps the licence it was published under. Issues: https://github.com/pdfluent/pdfluent-sdk/issues

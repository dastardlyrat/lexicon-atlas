# Lexicon Atlas desktop shell

Open the same Lexicon Atlas interface in an Electron window. The shell starts a local HTTP server on `127.0.0.1`, picks an available port, and serves the existing `dist/` directory. It does not build a dictionary or start a separate lexical engine.

## Start from a code-only checkout

Install Node.js with npm, then run this from the Lexicon Atlas repository root:

```sh
cd desktop
npm install
npm start
```

`npm install` may need network access to retrieve Electron and its dependencies. The start command runs the development scaffold; there is no packaged installer here.

**Expected first launch, without lexical data:** A window opens to the Sense view for `language`. The status reads **Lexical data is not installed**. The detail can report a missing `./data/manifest.json` or missing term index. This is the expected result of launching the code-only checkout, not an instruction to download anything automatically.

## Use a local dataset

1. Follow the [data installation guide](../DATA_INSTALLATION.md) from the repository root. Prepare only sources you have permission to use.
2. Complete finalization and validation. Check the [data mount guide](../dist/data/README.md) if the interface cannot load the result.
3. Restart the desktop shell. With compatible data, the status reports the dataset label and indexed spelling count. Search for a spelling in that dataset and inspect the Sense and Full word views separately.

The desktop shell serves the files already under `dist/`. A loopback address limits where that server listens; it does not enforce an offline policy for the renderer. Don’t use this scaffold as a network isolation boundary. See the [offline application outline](../OFFLINE_APP_OUTLINE.md) for work that remains open.

[Back to Lexicon Atlas](../README.md)

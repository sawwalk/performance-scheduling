# Performance scheduling

Tools for ordering the performances in a dance show so that nobody has to perform again too soon.

- **Schedule finder:** works out running orders for you, with optional pins (fix a performance to a slot) and breaks.
- **Schedule checker:** tests a running order you made yourself and shows who would not get enough rest.

You use both from a page in your web browser. The page runs only on your own computer, and your performer file is not sent anywhere.

**New here?** Follow the guide for your computer below, then the [user guide](docs/user-guide.md).

## Setup (one time)

Choose your computer. Each guide is complete on its own.

| Your computer | Set up for the first time | Start the page | Update to a new version |
|---|---|---|---|
| **Windows** | [Windows setup](docs/setup-windows.md#setup-one-time) | [Start on Windows](docs/setup-windows.md#start-the-page) | [Update on Windows](docs/setup-windows.md#update-to-a-new-version) |
| **Mac** | [Mac setup](docs/setup-mac.md#setup-one-time) | [Start on a Mac](docs/setup-mac.md#start-the-page) | [Update on a Mac](docs/setup-mac.md#update-to-a-new-version) |

Already set up? You only need **Start the page**, and **Update** when there is a new version. If something goes wrong, each guide ends with a table of fixes.

## Your data

Real performer names are personal data. Keep your performer file somewhere private, and do not commit it to a shared repository. The rules are in [docs/data-privacy.md](docs/data-privacy.md). The folder `data/examples/` has made-up files you can practise with.

## For developers and collaborators

- [docs/README.md](docs/README.md) is the index of all documents.
- [docs/project-brief.md](docs/project-brief.md) is the entry point: what the project is, where it stands and the key decisions.
- [docs/environment.md](docs/environment.md) describes Python, packages and developer tools.

To run the tests, install the developer extras instead of `.[ui]`, then run `pytest`:

    .venv\Scripts\python -m pip install -e ".[dev]"      (Windows)
    .venv/bin/python -m pip install -e ".[dev]"          (Mac)


## AI Diligence Statement

This project was created with the help of Claude AI, which was used for designing the project's structure, gathering requirements, writing code, debugging and creating documentation. I affirm that all AI-generated content and its outputs have been reviewed by a human and reflect my intention, and I take full responsibility for the work done by AI. This statement acknowledges the contribution of AI in this project.

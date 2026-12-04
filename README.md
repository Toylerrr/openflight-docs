<p align="center">
<img src="docs/assets/images/openflight-logo.svg" width="240" alt="OpenFlight logo">
  <br>
  <strong>Documentation</strong> for OpenFlight — the open-source DIY golf launch monitor
</p>

<p align="center">
  <a href="https://discord.gg/w8hhG4WVMN">
    <img src="https://img.shields.io/badge/Discord-join%20the%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join the OpenFlight Discord" />
  </a>
  <a href="https://buymeacoffee.com/colemangolfs">
    <img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-yellow?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white" alt="Buy Me a Coffee" />
  </a>
</p>

<p align="center">
  Related projects:
  <a href="https://github.com/open-flight/openflight">OpenFlight</a>
  &middot;
  <a href="https://github.com/open-flight/openflight-enclosure">Enclosure</a>
  &middot;
  <a href="https://github.com/open-flight/openflight-mobile-kmp">Mobile App</a>
</p>

> **This repository is documentation only** — build guides, setup instructions, and the
> hardware reference. The application source, React UI, and radar firmware live in
> [open-flight/openflight](https://github.com/open-flight/openflight).

> **This project is in active development.** Features may be incomplete, unstable, or change without notice. Contributions and bug reports are welcome!

📖 **Live documentation site:** <https://toylerrr.github.io/openflight-docs/>

OpenFlight is a golf launch monitor you build yourself: an OPS243-A Doppler
radar measures ball and club speed, a TI IWR6843 mmWave radar measures launch
angle and club path, and a Raspberry Pi ties everything together and streams
shots to your simulator. Every part is off the shelf, and everything is open
source.

## Repository layout

```
openflight-docs/
├── docs/                 # Zensical documentation site
│   ├── index.md          # Site home
│   ├── get-started/      # The rebuilt documentation (in progress)
│   ├── legacy/           # Archived pre-restart documentation, complete snapshot
│   └── assets/           # Images, stylesheets, scripts, and the OpenFlight logo
└── zensical.toml         # Site configuration and navigation
```

Pushes to `main` run
[`.github/workflows/docs.yml`](.github/workflows/docs.yml), which builds the
site with zensical in strict mode and deploys to GitHub Pages.

The archive under `docs/legacy/` is kept as a reference for existing builds —
it deploys under the `Legacy` nav section but should not be edited; new
documentation goes in `docs/`.

## Building and previewing the site

```bash
uv sync --group docs
uv run zensical serve       # live-reload preview at http://localhost:8000
```

Production build check (CI runs the same thing):

```bash
uv run zensical build --clean --strict
```

The project's uv environments cover Linux and macOS, so build the site on
either of those.

## Start here

- **[Getting Started](docs/get-started/getting_started.md)** — what to build and in which order
- **[Parts List](docs/get-started/parts.md)** — the bill of materials, with vendor links
- **[Raspberry Pi Setup](docs/get-started/raspberry_pi.md)** — install, configure, and auto-start
- **[Legacy documentation](docs/legacy/index.md)** — the complete archived site, for existing builds

## Contributing

Documentation changes are pull requests to this repository — see
[CONTRIBUTING.md](CONTRIBUTING.md) for the general guidelines. Run
`uv run zensical build --clean --strict` locally before submitting; CI fails
on broken internal links or nav entries.

## Community

Join the **[OpenFlight Discord](https://discord.gg/w8hhG4WVMN)** to ask build
questions, share results, and follow development.

## License

GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later).

<p align="center">
  <img src="assets/logo.png" width="120" alt="Aither" />
</p>

<h1 align="center">Aither</h1>

<p align="center">
  Local AI app and inference engine for agents. Run open-weight LLMs locally — private, on your machine.
</p>

<p align="center">
  <a href="https://github.com/zeklat/aither/releases/latest/download/Aither_2.6.4_x64-setup.exe">
    <img src="https://img.shields.io/badge/Download-Windows_x64-0078D4?style=for-the-badge&logo=windows11&logoColor=white" height="46" alt="Download for Windows x64" />
  </a>&nbsp;
  <a href="https://github.com/zeklat/aither/releases/latest">
    <img src="https://img.shields.io/badge/All_releases-6e5494?style=for-the-badge&logo=github&logoColor=white" height="46" alt="All releases" />
  </a>
</p>

<p align="center">
  <a href="https://x.com/anouarzeklat"><img src="https://img.shields.io/badge/Follow-@anouarzeklat-000000?style=flat&logo=x&logoColor=white&labelColor=1d9bf0" alt="Follow on X" /></a>&nbsp;
  <a href="https://x.com/anouarzeklat"><img src="https://img.shields.io/badge/Support-Contact_on_X-1d9bf0?style=flat&logo=x&logoColor=white" alt="Support on X" /></a>
</p>

---

## What is Aither?

Aither runs large language models **entirely on your device** — no cloud account, no
data leaving your machine. It ships an OpenAI-compatible local API
(`http://localhost:1337/v1`) so coding agents and tools can use your local models,
and it manages the inference engines (llama.cpp and friends) for you: downloads,
updates, model hub, and chat.

- **Private by design** — models and chats stay on your disk.
- **Model hub** — browse, download and run open-weight GGUF models.
- **Local API server** — point any OpenAI-compatible client or coding agent at it.
- **Agents** — connect external coding agents to your local models in one click.

## Install (Windows x64)

1. Grab the installer with the **Download** button above.
2. Run `Aither_2.6.4_x64-setup.exe`.
3. Pick **Anyone who uses this computer** to install into `C:\Program Files\Aither`
   (asks for administrator rights), or stay unelevated to install into `C:\Aither`.
   You can change the folder on the install-location page either way.
4. Launch Aither from the Start menu and pick a model from the hub.

> Windows SmartScreen may warn about the installer because it is not
> code-signed yet. Click **More info → Run anyway**.

New installers are published on the [releases page](https://github.com/zeklat/aither/releases);
the `downloads/` folder in this repository explains how they are published.

## Support & contact

- X / Twitter: [@anouarzeklat](https://x.com/anouarzeklat) — questions, bugs, feedback.
- Open an issue on this repository for reproducible bug reports.

## License

Apache License 2.0 — see [LICENSE](LICENSE).

---

<p align="center">
  <sub>© 2026 Aither · Built with ❤️ by <a href="https://x.com/anouarzeklat">anouar</a></sub>
</p>

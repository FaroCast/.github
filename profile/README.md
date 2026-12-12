<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FaroCast/farocast/main/docs/assets/wordmark-dark.svg">
    <img src="https://raw.githubusercontent.com/FaroCast/farocast/main/docs/assets/wordmark-light.svg" alt="Farocast" width="340">
  </picture>
</p>

<p align="center">
  <b>Own the archive, rent the reach.</b><br>
  A local publishing desk for writers who publish in many places, with a language model that can run on your own computer.
</p>

<p align="center">
  <a href="https://github.com/FaroCast/farocast/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/FaroCast/farocast?color=0E7470"></a>
  <a href="https://github.com/FaroCast/farocast/blob/main/LICENSE"><img alt="Licence: Apache 2.0" src="https://img.shields.io/badge/licence-Apache%202.0-0E7470"></a>
  <a href="https://github.com/FaroCast/farocast/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/FaroCast/farocast/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/FaroCast/farocast/discussions"><img alt="Discussions" src="https://img.shields.io/github/discussions/FaroCast/farocast?color=13243A"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/FaroCast/farocast/main/docs/assets/demo-write-approve.gif" alt="Farocast drafts Bluesky, Mastodon and LinkedIn posts from an article with a local model, and the posts wait in Approvals" width="860">
</p>

## What Farocast is

Most writers keep their work in one place and publish it in five. Farocast turns that around. Your writing stays in a
folder of Markdown files on your own disk, one folder per piece, and LinkedIn, X, Substack, Medium, Bluesky and
Mastodon are where people read it.

On top of that folder sits one desk with a calendar, an approval queue, a check of every post against writing rules you
keep in plain Markdown, the numbers and comments brought back from each platform, and a log of every step it took.
Nothing goes live without your approval. Nothing leaves your machine unless you pick a hosted model or turn a platform on.

The name comes from *faro*, the Spanish and Italian word for lighthouse (after the Pharos of Alexandria), and
*broadcast*. A lighthouse stays in one place and is seen from far off, which is how a writer's archive should work.

## Projects

| Repository | What it holds | Licence | Status |
|---|---|---|---|
| [farocast](https://github.com/FaroCast/farocast) | The app: FastAPI core, Studio interface (Next.js), desktop window (Electron), command line, docs | Apache 2.0 | [0.1.0](https://github.com/FaroCast/farocast/releases/tag/v0.1.0), 12 Dec 2026 |

## What it does

| | |
|---|---|
| Write and plan | Projects, an editor on your own files, platform previews, a calendar with quiet hours and daily caps |
| Check before it goes out | Every post is tested against your own rules (banned words, link format, length) before it can be approved |
| Publish | Official APIs for Bluesky and Mastodon; for LinkedIn, X, Substack and Medium it prepares the post and you press Post, or you opt in to an experimental browser mode that drives your own signed-in Chrome |
| Models | Ollama, LM Studio, llama.cpp and vLLM on your machine, or OpenAI, Anthropic, Gemini, OpenRouter and Groq, with a badge on every screen that says whether your text stays local |
| Learn from it | Reach and comments per post and per platform, replies drafted for you to edit, ideas pulled from your own archive |
| Web or desktop | `farocast start` for the browser, `farocast desktop` for its own window and tray icon |

## Quick start

```bash
git clone https://github.com/FaroCast/farocast.git
cd farocast
./install.sh            # add --desktop for the Electron window and menu launcher
./farocast start        # then open http://127.0.0.1:8765/studio/
```

A five-step setup wizard takes it from there. Linux and macOS, Python 3.10+ and Node 18+.
Watch the [95-second demo](https://github.com/FaroCast/farocast/blob/main/docs/assets/farocast-demo.mp4).

## Principles

- Your archive is a folder you own. Platforms change their rules, exports and reach every year; your Markdown does not.
- A person approves every post. Automation prepares, checks and reminds; it does not decide.
- Local first. The app listens on `127.0.0.1` only, with no account, telemetry or update check.
- Official APIs wherever a platform offers them to individuals, and plain warnings where it does not.

## Get involved

Farocast 0.1 is an early release for one writer on one computer. Next on the list are packaged desktop builds
(AppImage, dmg), a Docker image, a `pipx` install, a dark theme and Windows support.

- Questions and ideas go to [Discussions](https://github.com/FaroCast/farocast/discussions).
- Bugs and platform adapters go to [Issues](https://github.com/FaroCast/farocast/issues); start with [CONTRIBUTING.md](https://github.com/FaroCast/farocast/blob/main/CONTRIBUTING.md).
- Security problems are reported privately, as [SECURITY.md](https://github.com/FaroCast/farocast/blob/main/SECURITY.md) describes.

Maintained by [Dan Sage Khan](https://www.linkedin.com/in/sagekhan) ([GitHub](https://github.com/sage-khan)).
Farocast is independent and not affiliated with any of the platforms it posts to.

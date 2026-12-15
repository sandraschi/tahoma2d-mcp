# tahoma2d-mcp — Agent Guide

## What Tahoma2D is

Free **2D animation** desktop app — fork of **OpenToonz**, which descends from **Toonz** (Digital Video) and the **Studio Ghibli** ink & paint pipeline (e.g. *Spirited Away*). Users build `.tnz` scenes in **Tahoma2D.exe**. This repo only batch-renders via **tcomposer.exe** + optional ffmpeg MP4.

Lineage: `docs/TAHOMA2D_GUIDE.md` § Lineage.

## Server

| Port | Role |
|------|------|
| 11013 | FastMCP HTTP `/mcp` + REST |
| 11012 | Vite dashboard (start here for “what is this?”) |

## MCP tools

`tahoma2d_status` · `tahoma2d_project` · `tahoma2d_render` · `tahoma2d_export`

## Commands

```powershell
uv sync
just start    # or .\start.ps1
just test
```

User-facing explainer: `docs/TAHOMA2D_GUIDE.md`, webapp `/help`, `INSTALL.md`.

Install docs: `mcp-central-docs/standards/AGENT_INSTALL_REFERENCE.md`


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.

# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository nature

This is a personal knowledge base of technical notes (Markdown only). There is no build system, test suite, linter, or source code. `README.md` is empty. All work consists of creating or editing `.md` files in the repository root (flat structure, no subdirectories).

## Language

- **Reasoning:** Think in English.
- **Responses:** Reply to the user in Spanish.

## Content conventions

- **Note language:** The notes themselves are written in Spanish (the author's working language), with commands, config snippets, and paths kept verbatim. Keep new or edited notes in Spanish to match the existing ones; commit messages are English per the global instructions.
- **Topics covered** (Ubuntu 24.04/26.04 desktop and self-hosted tooling):
  - Voice dictation: Voxtype (`voxtype-*.md`), Handy, and Whisper servers (`faster-whisper-server-wsl-guia.md`, `speaches-whisper-server-wsl-guia.md`) running under WSL.
  - Disk/boot security: LUKS + TPM 2.0 auto-unlock and its reversal (`desbloqueo-automático-LUKS-TPM-2.0-*.md`, `bitacora-reversion-tpm-*.md`).
  - Desktop/remote tooling: GNOME Remote Desktop with GPU acceleration, rclone + Google Drive sync, Playwright MCP with Brave for Claude Code.
- **Document types:** step-by-step guides (`*-guia*.md`), diagnostic notes (`*-diagnostico-*.md`), and dated logs (`bitacora-*.md`, which start with `**Fecha:**` / `**Objetivo:**` headers followed by numbered sections such as "Estado inicial detectado").
- Notes cross-reference one another through shared context (e.g., the Voxtype notes build on the Whisper server notes; the TPM bitácora reverts the TPM guide). When changing a procedure in one note, check the related ones for consistency.
- Filenames are lowercase, hyphen-separated, and descriptive, with the target OS version when relevant. One existing file contains an accent (`desbloqueo-automático-...`); quote it in shell commands.
- Shell snippets use fenced blocks tagged `bash`. Some older notes (e.g., `configurar-rclone-ubuntu-guia.md`) were pasted from chat output and contain artifacts like "Usa el código con precaución." that can be cleaned up when touched.

## Git

Single `main` branch, commits made directly to it, with short descriptive messages.

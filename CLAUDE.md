# CLAUDE.md

## Repository Overview

`FixWindows10` is a bilingual (Bulgarian + English) knowledge base of troubleshooting guides and fixes for Windows 10, Windows 11, Microsoft Outlook, Office 365, BIOS/UEFI boot configuration, and Veeam Endpoint Backup.

- All guides live in `README.md` with supporting screenshots in the repository root.
- License: MIT (`LICENSE`).

## Editing Conventions

- **Bilingual parity:** `README.md` contains both `## Български` and `## English` sections with matching content. Any new guide or update must be added to both sections.
- **No personal or client data:** Never commit real usernames, hostnames, email addresses, passwords, tokens, or client-specific paths in text or screenshots. Use generic placeholders (`%username%`, `%localappdata%`, `<resource>`, `<version>`).
- **Screenshots:** Reference images with relative paths (e.g., `VeeamServiceIssue.png`, not `/VeeamServiceIssue.png`) and verify they contain no sensitive data before committing.
- **Safety warnings:** Keep warnings in place for Registry edits, service/VSS modifications, and recursive cleanup commands.

## Git & Publishing

- Public repository (`svetlyobg/FixWindows10`).
- Keep local `git config user.email` set to GitHub's no-reply address (`16277491+svetlyobg@users.noreply.github.com`); do not modify global Git config.
- Do not commit IDE folders (`.vs/`) or OS/temporary files (covered by `.gitignore`).

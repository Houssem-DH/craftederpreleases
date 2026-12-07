# Crafted ERP releases

Installers for **Crafted ERP** by Nova Crafted. Each release ships the ERP, the
CrafteDB database service and the CrafteDB Studio app in one Windows setup.

**Download:** open the [latest release](https://github.com/Houssem-DH/craftederpreleases/releases/latest)
and run `CraftedSetup-<version>.exe`.

Installed copies of Crafted ERP check this page when they start. When a newer
version is out, they show its notes in the **What's new** window and offer to
install it.

## Requirements

- Windows 10 or 11, 64-bit
- Free disk space for the app and your data
- Administrator permission while installing

The installer brings everything else it needs: the Visual C++ runtime, the
WebView2 runtime, and PostgreSQL inside CrafteDB.

## Checking a download

Each release has three files:

| File | What it is |
| --- | --- |
| `CraftedSetup-<version>.exe` | The installer |
| `CraftedSetup-<version>.exe.sha256` | Its SHA-256 checksum |
| `CraftedSetup-<version>.exe.sha256.sig` | Ed25519 signature of the checksum file |

Crafted ERP refuses an update unless the checksum matches **and** the signature
verifies against the update key built into the app. You can check the checksum
yourself in PowerShell:

```powershell
(Get-FileHash .\CraftedSetup-0.2.0.exe -Algorithm SHA256).Hash.ToLower()
Get-Content .\CraftedSetup-0.2.0.exe.sha256
```

The two values must be the same.

## Publishing a release (maintainers)

1. Create a release with the tag `v<version>`, for example `v0.2.0`. The tag
   must be newer than the installed version, or the app will not offer it.
2. Title it `Crafted ERP <version>`.
3. Attach all three files. The names must match exactly, or the app will not
   find the installer.
4. Paste the release notes, in the format below, as the description.
5. Tick **Set as the latest release**, then publish.

Keep the update signing key private. If it is lost, installed copies cannot
verify any future update.

## Release notes format

The app reads Markdown and shows it in its **What's new** window. Write one
block per language; each user sees their own (English is the fallback):

```markdown
<!-- lang:en -->
One or two sentences that sum up the release.

## New
- **Short bold lead.** One sentence on what it does for the user.

## Improved
- **What got better.** Mention places like **Settings → Branding** in bold.

## Fixed
- What no longer goes wrong.

## Security
- What is safer now.

<!-- lang:fr -->
...

<!-- lang:ar -->
...
```

- Sections named **New**, **Improved**, **Fixed** or **Security** (or their
  French and Arabic equivalents: Nouveautés, Améliorations, Corrections, Sécurité,
  جديد, تحسين, إصلاح, الأمان) get a coloured tag. Any other heading is shown as written.
- Supported formatting: `##` headings, `-` bullets, `**bold**` and `` `code` ``.
  Links, images and HTML are shown as plain text.
- Keep the whole description under 12,000 characters (all languages together).

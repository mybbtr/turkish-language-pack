# MyBB Turkish Language Pack

**English** · [Türkçe](README.tr.md)

A community-maintained Turkish translation of the [MyBB](https://mybb.com) forum software, published by
[MyBB Türkiye](https://mybb.tr).

| | |
|---|---|
| Compatible MyBB version | 1.8.41 (see [CHANGELOG.md](CHANGELOG.md)) |
| Download | [Releases](../../releases) |
| Announcements | [mybb.tr](https://mybb.tr) |

## About the project

MyBB ships in English only. Translations are left to the community. This project provides a complete
Turkish translation that is kept in step with every MyBB release, so that Turkish forums can upgrade
without waiting for, or patching together, a language pack.

The pack is one of three related projects, always released in this order:

1. **turkish-language-pack** (this repository): the language files.
2. **turkish-installer**: the official MyBB package with a Turkish setup wizard and Turkish defaults.
3. **turkish-upgrade**: the files needed to upgrade an existing Turkish forum to a new MyBB version.

## What has been done

- **Full coverage.** Every language file of MyBB 1.8.41 is translated: the front end, the Moderator
  Control Panel, the Admin Control Panel and the help documents (104 files).
- **Settings in Turkish.** The titles, descriptions and options of all 300 board settings (735 strings) are
  part of the language pack rather than the installer. Existing forums therefore see the settings page in
  Turkish as soon as the pack is installed.
- **Reviewed translation.** The first draft was produced with machine translation and then reviewed:
  leftover English text, broken placeholders, inconsistent terms and Turkish grammar issues were corrected.
  Terminology is fixed in a glossary ([GLOSSARY.md](GLOSSARY.md)), and spelling follows the Turkish Language
  Association (TDK).
- **Editor-compatible files.** The files use the same format the MyBB language editor writes, so editing
  them from the Admin Control Panel produces no unrelated changes.
- **Release process.** Each new MyBB release is compared with the previous one, and only new or changed
  strings are translated. Every change is checked automatically for PHP syntax, and each tagged version is
  published as a release zip.

Planned: a manual review of the wording in Admin Control Panel descriptions and help documents, based on
community feedback.

## Installation

1. Download the zip that matches your MyBB version from [Releases](../../releases).
2. Upload the **contents** of the `Upload/` folder to your forum's root directory
   (`inc/languages/turkish.php` and the `inc/languages/turkish/` folder).
3. Admin CP → Configuration → Settings → General Configuration → **Default Language**: `Türkçe`.
4. To use the Admin Control Panel in Turkish: Admin CP → Home → Preferences → **Admin Control Panel Language**.

For a new forum installed in Turkish from the start, see the
[turkish-installer](../../../turkish-installer) repository.

## Contributing

Found an incorrect or awkward translation? [Open an issue](../../issues/new/choose) or send a pull request.
Details: [CONTRIBUTING.md](CONTRIBUTING.md) (in Turkish) · Terminology: [GLOSSARY.md](GLOSSARY.md)

## Repository layout

```
Upload/                       the pack itself; its contents go to the forum root
  inc/languages/turkish.php
  inc/languages/turkish/
```

## License

Licensed under [LGPL-3.0](LICENSE), like MyBB.

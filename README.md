# slovenskypravopis

Claude Code skill: kontrola slovenského pravopisu podľa [Pravidiel slovenského pravopisu](https://www.juls.savba.sk/psp_2013.html).

A Claude Code skill that proofreads Slovak spelling, punctuation and capitalisation.

## Install

```sh
claude plugin install slovenskypravopis --marketplace h1rjak/slovenskypravopis
```

Then run `/reload-plugins` and use `/slovenskypravopis:slovenskypravopis`, or just ask Claude to check Slovak text.

## What it uses

- A short checklist written for this skill.
- The rules PDF, downloaded from JÚĽŠ SAV to `~/.cache/slovenskypravopis/` on first use.
- Single-word lookups at [slovnik.juls.savba.sk](https://slovnik.juls.savba.sk/). The portal publicly lists recently searched words.

Reading the PDF works out of the box on macOS; elsewhere it needs `pdftotext`.

Not affiliated with or endorsed by Jazykovedný ústav Ľ. Štúra SAV. The Pravidlá are their copyrighted work and are not included here.

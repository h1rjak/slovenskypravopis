---
name: slovenskypravopis
description: Check and fix Slovak spelling, punctuation and capitalisation against Pravidlá slovenského pravopisu (PSP 2013, JÚĽŠ SAV), with word lookup in its dictionary. Use when writing or reviewing any Slovak text (websites, UI strings, emails, documents), or when asked for "pravopis", "slovenský pravopis", "skontroluj text" or a Slovak proofread.
---

# Slovenský pravopis

Source: https://www.juls.savba.sk/psp_2013.html. The 2013 (4th) edition is an unchanged reprint of the 3rd, with some printing errors removed. It has a rules part (PDF) and a dictionary part (online).

## How to run

1. Collect every visible string: page text, headings, buttons, labels, `title`, meta description, `alt`, `aria-label`, and strings set from scripts, including error messages.
2. Check them against the checklist below. For anything not covered or in doubt, read the PDF page or look the word up before deciding.
3. Change only what a rule or the dictionary requires. Cite the page or entry for each change. Leave style choices alone.
4. Registered company names, official register wording and quotations: flag, do not rewrite.
5. After editing code, run the project's tests: they may match on exact strings.

## Dictionary lookup

One word per request, only words you doubt:

```sh
curl -sSG https://slovnik.juls.savba.sk/ -d d=psp --data-urlencode "w=náhľad" | sed -n '/kodifikačná príručka\./,/<!--/p' | sed 's/<[^>]*>/ /g; s/<!--//'
```

- **Privacy:** the portal publicly lists recently searched words. Never send names, addresses, e-mails or phrases taken from private text. If unsure, do not look it up.
- Empty output means no entry. Derived and newer words are often missing, so this alone is not an error. Look up the base word.
- Do not loop over a whole text.

## Rules PDF

The PDF is copyrighted and is not part of this skill. Download it once:

```sh
mkdir -p ~/.cache/slovenskypravopis && curl -fsSL -o ~/.cache/slovenskypravopis/psp.pdf https://www.juls.savba.sk/ediela/psp2000/psp.pdf
```

Read pages by number (arguments at the end). On macOS:

```sh
osascript -l JavaScript -e 'ObjC.import("PDFKit"); function run(a){const d=$.PDFDocument.alloc.initWithURL($.NSURL.fileURLWithPath(a[0])); return a.slice(1).map(n=>"== "+n+"\n"+ObjC.unwrap(d.pageAtIndex(n-1).string)).join("\n")}' ~/.cache/slovenskypravopis/psp.pdf 55 56
```

Elsewhere: `pdftotext -f 55 -l 56 ~/.cache/slovenskypravopis/psp.pdf -`

Page numbers below are PDF pages. References such as `s. 96` inside the PDF text are pages of the printed book.

## Checklist

### Čiarka (55–59)
- Set off every subordinate clause: before `že, keď, lebo, aby, ak, ktorý` (and `ako` when it starts a clause), and after the clause if the sentence goes on.
- Two subordinating conjunctions in a row take no comma between them: `že ak`. After `a/ale`, the comma goes before the conjunction only: `…, a keď sme prišli, …`.
- Set off oslovenie (forms of address), interjections, parentheticals, `prosím vás`, and free (omissible) postposed modifiers. A restrictive modifier gets no comma.
- Comma before `ale, no, lež, a preto, a tak, a to, ba`. No comma before a plain joining `a, i, aj, ani, alebo, či`.
- Repeated conjunctions (`aj – aj, buď – alebo, ani – ani`): comma before the second and later ones.
- No comma in a comparison without a verb: `lepšie ako vlani`.
- One-line address: commas between the parts.

### Bodka, výkričník (52–55)
- No full stop after headings, captions, signs, short notices, field values in forms.
- Plain instructions end with a full stop, not `!`.
- Ordinals in digits take a full stop: `1. poschodie`. No full stop after units and symbols: `cm`, `MB`, `h`.

### Pomlčka, spojovník, úvodzovky, tri bodky (60–64)
- Pomlčka `–` has spaces, also in ranges: `1980 – 1990`, `strana 5 – 12`.
- Spojovník `-` has none: `slovensko-český`, `3-izbový`, `7,5-percentný`.
- Slovak quotes: `„text“`.
- `…` is attached to the unfinished word: `Odosielam…`.

### Čísla (24, 59)
- Decimal comma: `10,25`. Group long numbers with spaces: `28 565`. Years without a space.

### Veľké písmená (27–40)
- Multiword proper name: capital on the first word only (`Slovenská republika`), except proper names inside it and town names (`Nové Mesto nad Váhom`).
- A generic noun is lowercase: `hotel Devín`, `ministerstvo`.
- `vy, váš, ty, tvoj`: lowercase in instructions and advertising; capital `Vy, Váš` in direct correspondence.

### Hlásky a predpony (15–19)
- `y/ý`: in the prefix `vy-/vý-`, after `k, g, ch, h` in native words, in vybrané slová and their derivatives, and in endings by declension pattern. Loanwords keep the source `y`. Mind the pairs `byť/biť, my/mi, tým/tím`, `pekný/pekní`.
- `ä` only after `p, b, m, v`.
- Predpona `s-` before voiceless consonants, `z-` before voiced ones and vowels, always `zo-`: `sčítať`, `zblízka`, `zorganizovať`.
- Predložka `z/zo` + genitive, `s/so` + instrumental, whatever the pronunciation.
- No mäkčeň on `d, t, n, l` before `e, i, í` in native words.
- Rytmické krátenie: pages 70–72.

## Limits

PSP covers spelling and punctuation. It does not settle grammar, style or word choice. Say so when a question falls outside it.

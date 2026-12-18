---
name: slovenskypravopis
description: Check and fix Slovak spelling, punctuation and capitalisation against Pravidlá slovenského pravopisu (PSP 2013, JÚĽŠ SAV), with word lookup in its dictionary, plus a naturalness pass so Slovak copy does not read as translated or machine-written. Use when writing or reviewing any Slovak text (websites, UI strings, emails, documents), or when asked for "pravopis", "slovenský pravopis", "skontroluj text", a Slovak proofread, or to make Slovak text sound natural / less AI.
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
- Set off hodnotiace častice that express the speaker's stance on the whole sentence: `Bohužiaľ, teraz sa musíme rozlúčiť.` `Bude to, naopak, veľké potešenie.` A particle tied to one word takes none: `Iste bude mať radosť.` `Bol zrejme vzrušený.` Also set off kontaktové výrazy: `Vieš, to sa nepatrí.` `Pomôžte mi, prosím vás.`
- `Po prvé, po druhé` usually take no comma (`Po prvé nie je to pravda a po druhé…`); with stress they stand alone and do.
- Set off a voľný (omissible) prívlastok, doplnok and prístavok: `Chlapci, synovia, kráčali za ním.` `Váhostav, a. s., Žilina`. A tesný prívlastok takes none: `Dom postavený na piesku sa zrúti.`, nor `my Slováci`, `jazyky ako slovenčina a čeština`. Introduced by `napr., resp., t. j., čiže, ako`: comma before, and after if the sentence goes on. After `resp., eventuálne, prípadne` plus a single word, no closing comma: `ojazdené, resp. aj nové auto`.
- Set off rozvité prechodníkové konštrukcie and `stručne povedané, pravdu povediac`.
- No comma before a question word standing alone or in `mať kde/čo/koho` constructions: `Nevedel ako.` `Mám kde bývať.` `Nebolo čo robiť.` But with an infinitive clause there is one: `Nevedel, ako sa zachovať.`
- Before `a, i, aj, ani, alebo, či` joining main clauses a comma is not written, but PSP allows one when the relation is clearly contrastive or gradational (`Koniec fašiangov tu, a zima nepopúšťa`). Do not flag either form.
- Quoted speech: the comma of the introducing clause goes before the closing quote, `„Večer neprídem,“ povedal a odišiel.` A full stop, `?` or `!` of a whole quoted sentence also stands before the closing quote; for a single quoted word or phrase the closing quote comes first, `„impozantný výkon“, ako sa hovorilo.`

### Bodka, výkričník (52–55)
- No full stop after headings, captions, signs, short notices, field values in forms.
- Plain instructions end with a full stop, not `!`.
- Ordinals in digits take a full stop: `1. poschodie`. No full stop after units and symbols: `cm`, `MB`, `h`.

### Pomlčka, spojovník, úvodzovky, tri bodky (60–64)
- Pomlčka `–` has spaces, also in ranges: `1980 – 1990`, `strana 5 – 12`.
- Spojovník `-` has none: `slovensko-český`, `3-izbový`, `7,5-percentný`.
- Slovak quotes: `„text“`.
- `…` is attached to the unfinished word: `Odosielam…`.
- Spojovník: compound adjectives of separate parts `slovensko-český`, `literárno-hudobný`; one unit, no hyphen: `žltozelený`, `vedeckovýskumný`, `blízkovýchodný`. Digits + suffix: `3-izbový`, `45-ročný`, `2- a 5-litrový`. Approximation `dva-tri týždne`. Do not use a hyphen for `stredné odborné učilište stavebné`.
- Dvojbodka: introduces a list or an explanation (`Kolesá rozoznávame: diskové, lúčové.`), direct speech and ratios and scores, written without spaces around the colon per PSP's note (`1:4`, `0:0`). Bodkočiarka: separates larger parts of a long sentence or list groups.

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
- Rytmické krátenie (70–72): two long syllables do not stand next to each other inside a word, so an ending after a long syllable is short. Long = long vowel, diphthong (`ia, ie, iu, ô`), long `ĺ, ŕ`. Pairs, long stem → short ending, then the same ending after a short stem:
  - Adjectives: `krásny, krásneho, krásnym` (not `krásného, krásným`) but `pekný, pekného, pekným`. Likewise `čierny, čiernemu, čiernym` but `cudzí, cudzieho`.
  - Dat. and loc. pl. of f. and n.: `riekam, riekach`, `miestam, miestach`, but `ženám, ženách`, `mestám, mestách`.
  - Verbs: `chválim, chváliš, chvália` but `robím, robíš, robia`; `spievam, spievaš`, but `volám, voláš`.
  - Gen. pl.: `čiarok, sviečok, okienok` (after long) but `matiek, učiteliek` (after short); doublets `výher/výhier, číslo – čísel/čísiel`.
  - Suffixes after a long syllable: `vrátnik, lekárnik, mliečny, európsky, taliansky, bábkar, mliekareň` (not `-ník, -ný, -ský, -ár`).
  - Exceptions (no shortening): `lístie – lístia – lístiu`, gen. pl. `básní, piesní`, `krokodílí, páví`, `rozumieť` type (`zmúdriem, zmúdrie`), 3rd pl. `chvália, ľúbia`, `-iar` (`míliar, bieliareň`), compounds (`tisícnásobný, druhýkrát`), `niekým, niečím`, prefixes `ná-, zá-, sú-` (`nátierka, zásielka, súčiastka`).

## Naturalness pass (style, not spelling)

PSP does not cover this. Run it after the spelling check when the text is new copy, or when asked to make it sound natural. It is a set of heuristics: a hit is a reason to reread the sentence, not an error. Decide by ear, and change only what improves the sentence.

How solid each part is:
- **Sourced:** the `znieť` rule and the copywriting examples marked (TASR), (Starinský).
- **Research on machine text** (general, not Slovak-specific): it tends to be more formal and impersonal, with more nouns and fewer adjectives and adverbs, lower lexical variety and more repetition, and it favours "not X but Y" contrasts, lists of three, rhetorical questions and anglicisms. No source gave a Slovak list of such phrases.
- **Word lists** (calques, bohemisms, AI phrases) come from popular guides and two community repos, see "Sources and how far to trust them" at the end. They are suggestions, not norm. The rest is the author's working knowledge of Slovak style. Nothing here was verified in the JÚĽŠ advice service; if a case matters, look the word up (see Dictionary lookup).

### Calques from English
- `znieť` with a person or text as subject, meaning "seem, be like" (`znieš ako tvoja mama`, `znela, akoby bola unavená`): not Slovak. `znieť` goes with sounds and with things like `dohoda znie na dva roky`. Say what you mean: `pôsobí, vyzerá, hovorí ako`. (TASR, Jazykové okienko, 18. 4. 2019)
- Word-for-word idioms seen in popular Slovak guides (databazaslov.sk, kalky repo, slovak-humanizer; not codified norm):
  - `to robí / dáva zmysel` (it makes sense) → `to má zmysel`, `to je logické`. `dávať zmysel` is very common now, so this is a taste call.
  - `na konci dňa` (at the end of the day) → `napokon`, `v konečnom dôsledku`.
  - `to spraví rozdiel` (make a difference) → `to niečo zmení`, `to pomôže`.
  - `vezmi to ľahko` (take it easy) → `ber to s nadhľadom`, `netráp sa tým`.
  - `mám chuť na niečo` (I feel like) → `chce sa mi niečo`; fine when it is about food.
  - `eventuálne/eventne` used for English "eventually" → `nakoniec`, `napokon`; `actually` → `naozaj`, `vlastne`, not `aktuálne`.
  - `seriózny problém` → `vážny problém`; `kontent` → `obsah`; `deadline` → `termín`; `feedback` → `spätná väzba`; `best practices` → `osvedčené postupy`; `aplikovať sa na pozíciu` → `uchádzať sa o miesto`; `berie EPUB` → `podporuje EPUB`.
  - Product copy that gives things human verbs and places (`výhoda leží v cene`, `konkurencia dostáva latku`, `varianta sadne do bytu`): say it plainly, `výhodou je cena`, `hodí sa do malého bytu`.
  - `Maj pekný deň` → `Pekný deň!` or `Želám pekný deň`.
  - Also: `v dnešnom svete / v dnešnej dobe` as an opener, `brať na vedomie` as filler, `jedna z najlepších` in every line.
- Grammar slips that come from English: `kontaktovať na nás` → `kontaktovať nás`; `pre tento rok` (for this year) → `na tento rok`; `kliknúť na „Submit“ tlačidlo` → `kliknúť na tlačidlo „Odoslať“`.
- Do not reflexively "fix" long-settled forms (`dajte nám vedieť` is ordinary now). Flag only what a careful Slovak writer would also wince at.

### Stiff, nominal, bureaucratic style
- Noun + empty verb where one verb will do: `vykonať úpravu` → `upraviť`, `uskutočniť platbu` → `zaplatiť`, `zabezpečiť doručenie` → `doručiť`, `realizovať objednávku` → `vybaviť objednávku`, `poskytnúť informácie` → `povedať, napísať`.
- Heavy connectors: `za účelom`, `v rámci`, `prostredníctvom`, `v prípade, že`, `v súvislosti s`, `disponovať`. Prefer `na, aby, cez, pomocou, ak, pri`.
- Passive and impersonal subjects: `Produkt bol vytvorený, lebo…` → `Vytvorili sme produkt, ktorý…`. (Starinský) Name who does what.
- Stacked genitives (`spracovanie objednávky zákazníka zo strany predávajúceho`): split the sentence. Exception: legal and official texts, which keep their wording; flag, do not rewrite.

### Marketing and web-copy tells
- Stock openers about "every one of us" or "in today's world": cut and start with the second sentence. (Starinský)
- Empty superlatives and promises: `jedinečný, komplexný, široká paleta, na mieru šité, najvyššia kvalita, profesionálny prístup`. Replace with a concrete fact (size, price, time, material) or delete. Do not invent facts to replace them.
- Poetic metaphor in product copy, all caps, exclamation marks. (Starinský)
- Negative framing: `Nebuďte poslední!` → `Buďte medzi prvými.` (Starinský)
- One paragraph, one idea. Address one reader, not `vy všetci`.
- Fake warmth: `s láskou, s radosťou ponúkame`, `tešíme sa, že ste tu`. Be friendly through specifics, not adjectives.

### Patterns that read as machine-written
- `Nie je to len X, ale aj Y` / `nejde o X, ale o Y`.
- Lists of exactly three items, or three parallel sentences, everywhere.
- Rhetorical questions as headings or openers; a summary sentence that repeats the paragraph.
- Em-dashes: Slovak uses a spaced `–` and far less of it. Several per paragraph is a tell.
- Same sentence length and rhythm throughout; every sentence starting the same way. Mix short and longer sentences.
- Abstract nouns where a person or object could act (`riešenia, možnosti, proces, prístup`).
- Hedging filler: `v podstate, vlastne, určitým spôsobom, do istej miery`.
- Stock phrases (slovak-humanizer list, author's observation): openers `Tento článok sa zameriava na…`, `Žijeme v dobe, keď…`; padding `mení pravidlá hry`, `v neustále sa meniacom svete`, `umožňuje efektívnejšiu prácu`; filler `Je dôležité poznamenať, že…`, `Stojí za zmienku, že…`, `Vo všeobecnosti…`; closers `Na záver…`, `Čaká nás vzrušujúca cesta`; overused words `kľúčový, zásadný, okrem toho, navyše, v súlade s, ponoriť sa do, synergia`.
- Structure tells: a verbless triad used as ornament; meta-comments (`zaujímavé je, že…`); a verdict or number added after a plain fact; defending a number in advance (`nejde o náhodné číslo`); swapping synonyms for the product name to avoid repetition; one sentence template repeated across paragraphs; three or more sentences in a row starting `Tento/Táto/Toto`; copula avoidance (`slúži ako most` instead of `je`); pairs that say the same twice (`efektívne a účinné`); fake intimacy (`úprimne povedané…`); clickbait headings.
- Give the sentence a doer. Open with who does what, not with a passive or an abstract subject.
- Never invent numbers or facts to make copy concrete. Mark gaps for the owner instead.

### Typography tells
- Slovak quotes `„text“`; spaced en dash `–`, not an unspaced em dash; decimal comma `3,14`; thousands with a space `1 200`; non-breaking space before `%` and `€` (`5 %`, `29 €`).
- Dates `4. 5. 2026` or `4. mája 2026`, not `4/5/2026`; time `14:30`; `v roku 2026`; `EÚ`, not `EU`.
- Headings in sentence case, not English Title Case.
- Diacritics must be present everywhere (`správne`, `ďakujem`, `možnosť`); missing ones in a UI string are a bug, not style.

### Czech and other contact traces
- Bohemisms creep in through translation, templates and Czech-written source copy. Most useful for shops, UI and email (Lexika.sk, Lexman, Teraz.sk, kalky repo):
  - Suffix `-átko/-ítko` → `-adlo/-idlo`: `tlačítko` → `tlačidlo`, `sluchátko` → `slúchadlo`, `lehátko` → `ležadlo`, `kružítko` → `kružidlo`. Exceptions with another form: `lízatko` → `lízanka`, `vodítko` → `vôdzka`, `razítko` → `pečiatka`; `pravítko` is standard.
  - Function words: `jako` → `ako`, `nebo` → `alebo`, `tady` → `tu`, `teď` → `teraz`, `dneska` → `dnes`, `zítra` → `zajtra`, `víc` → `viac`, `ačkoli` → `hoci`, `neboť` → `lebo`, `kdyby` → `keby`.
  - Verbs and nouns: `doporučiť` → `odporučiť/odporúčať`, `obdržať` → `dostať`, `doprovod` → `sprievod`, `sada` → `súprava`, `závada/vada` → `chyba`, `porucha`, `jednat` → `konať, rokovať`, `postrádať` → `chýbať`.
  - Things: `rohlík` → `rožok`, `pomazánka` → `nátierka`, `kufr` → `kufor`, `límec` → `golier`, `prádlo` → `bielizeň`, `krajka` → `čipka`, `kojenec` → `dojča`, `mlsný` → `maškrtný`, `guličkové pero` → `guľôčkové pero`.
  - Constructions: `jedná se o` → `ide o`; `nejde vypnout` → `nedá sa vypnúť`.
  - Do not purge words only because Czech has them too. `robot`, `knieža`, `koleda` are Czech-origin but standard Slovak. Some `-tko` words are settled in use (Kárčová 2012). Check with the dictionary before changing a doubtful one.

### Web UI and form conventions
- Pick one form of address (vykanie by default for a shop) and keep it everywhere, including buttons, errors and legal text. `vy, váš` lowercase in website text, ads and instructions; capital `Vy, Váš` only in individual correspondence such as a personal e-mail or letter (JÚĽŠ advice archive on jazykovaporadna.sme.sk and PSP; the archive answers are old, PSP is the authority).
- No tykanie/vykanie rule for Slovak shops exists in the sources found. Choose by audience and brand, then stay consistent.
- Buttons and links: short verb in the imperative or infinitive, no full stop (`Pokračovať k objednávke`, `Odoslať správu`).
- Error messages: say what is wrong and what to do (`Zadajte PSČ v tvare 066 01.`), no blame, no exclamation marks.
- Avoid `prosím` in every line; use it where a request would otherwise be curt.

### How to apply
1. Read each string aloud (in your head, in Slovak). If you would not say it to a customer across a counter, rewrite it.
2. Swap abstract nouns for verbs and a doer: who does what.
3. Keep every concrete fact exactly as in the source (prices, sizes, names, legal wording). Naturalness never justifies changing meaning or adding claims.
4. Prefer the shorter plain word when it means the same.
5. Never edit text the user marked as official or copied from elsewhere (legal pages, registered names). Report suspected issues instead.
6. Offer one or two alternatives when it is a taste call, and say which you would pick and why.
7. After changing strings in code, run the project's tests.

Worked example (from a real shop page):
- Before: `Svoju fotku si pred objednaním pozriete v náhľade na stene.` (stiff, abstract `náhľad`)
- After: `Ako bude vyzerať, uvidíte ešte pred objednaním.`
- Before: `Desať rozmerov od 40 × 40 do 120 × 120 cm, ceny od 29 €.` as the opening line (a spec sheet, not a sentence to a person)
- After: lead with the human part (`Fotku z dovolenky… si môžete zavesiť na stenu.`), then the sizes and price.

### Corpus check for doubtful phrases (JÚĽŠ tools, https://www.juls.savba.sk/tools.html)
When a phrase may be a calque and the guides disagree, see whether real Slovak text uses it, and compare with the alternative:
- Slovenský národný korpus, https://korpus.sk/ (the national corpus) and the web corpora ARANEA, http://aranea.juls.savba.sk/ (plain HTTP). A phrase that is frequent in several text types is probably settled usage; one that appears only in translations, ads or machine-like text is suspect.
- Chybový korpus slovenčiny, https://www.juls.savba.sk/errcorp.html: real errors with corrections.
- Kolokácie, https://www.juls.savba.sk/kolokat.html: which words usually go together (`robiť/dávať/mať zmysel`).
- Rekonštrukcia diakritiky, https://www.juls.savba.sk/diakritik.html, for text that lost its diacritics.
- Slovník, https://slovnik.juls.savba.sk (see Dictionary lookup).
Only the dictionary has a verified scriptable query here. The corpora have web interfaces; whether they accept scripted queries was not checked, so use them by hand and, as with the dictionary, never send private text, only the generic phrase in doubt.

### Sources and how far to trust them
- **Authoritative for spelling only:** PSP 2013 (above). JÚĽŠ advice: web archive at https://jazykovaporadna.sme.sk/ (answers are old), phone line Mon/Wed/Thu 9:00–11:00 (https://www.juls.savba.sk/poradna.html).
- **Solid but narrow:** TASR Jazykové okienko on `znieť` (https://www.teraz.sk/slovencina/slovencina-ako-znie-floskula-ktora-j/390740-clanok.html); Kárčová, bohemizmy s formantom `-tko` (https://korpus.juls.savba.sk/attachments/publications/2012-karcova-bohemizmy.pdf); Horváth, Štylistika súčasného slovenského jazyka (https://fphil.uniba.sk/fileadmin/fif/katedry_pracoviska/ksj/publikacie/Stylistika_SSJ.pdf) for nominal and administrative style.
- **Popular guides (useful word lists, not norm):** https://databazaslov.sk/kalky/, https://www.lexika.sk/blog/bohemizmy-cechizmy-v-slovencine/, https://www.lexman.sk/blog/2022/bohemizmy-alebo-ked-neprekladame-cestinu/, https://www.teraz.sk/slovencina/slovencina-bohemizmy-v-lubeznej-slov/403496-clanok.html, copywriting examples from https://www.startitup.sk/10-najcastejsich-chyb-webcopywritera-amatera/ (2014, Starinský).
- **Community skills, author observations (checked against nothing official):** https://github.com/zdenekdvorak-linki/kalky (39 Slovak calques, 45 bohemisms, AI-phrase rules; data CC BY 4.0, so keep this credit) and https://github.com/kuzmany/slovak-humanizer (lists of AI phrases, calques, typography; licence not checked). Entries above were re-worded from these and from the guides; treat them as suggestions.
- Not found: any scientific list of AI phrases in Slovak, any rule on tykanie/vykanie for shops. Self-reported detector results in community repos are unverified; do not optimise for detectors, optimise for a reader who would believe a person wrote it.

## Limits

PSP covers spelling and punctuation. It does not settle grammar, style or word choice. The naturalness pass above is heuristic and only partly sourced. Say so when a question falls outside PSP, and say which part of the advice rests on a source and which on judgement.

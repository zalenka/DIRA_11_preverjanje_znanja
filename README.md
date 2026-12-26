# Koda za izpit

Interaktivna stripovska igra za učenje za ustni izpit pri predmetu **Didaktika računalništva s prakso** (UL PEF).

Študent je praktikant pri učiteljici računalništva Maji. Šest dni spremlja pouk iz učnih stripov 1A–5A in predavanja P12, rešuje izzive, sestavljanke in ključavnice, se samovrednoti in na koncu dneva izpitna vprašanja pove na glas. Za vsak dan so na voljo še trije mojstrski izzivi na novih primerih in na višjih ravneh. Ni točk in ni lestvice: zbira števke kode 2027, koščke zemljevida in zvezde na zemljevidu znanja.

## Kaj je novo v 2. različici

- **Povej na glas.** Študent vklopi mikrofon in odgovori na izpitno vprašanje. Med govorjenjem se mu odgovor sproti izpisuje v okencu. Po koncu posnetek posluša, prepis po potrebi popravi in ga primerja s ključnimi točkami (pri vsaki točki dobi namig, katere ključne besede so v prepisu). Nato se umesti: začenjam, na poti ali zmorem.
- **Mojstrski izzivi.** 18 novih izzivov (3 na dan) na ravneh analizirati, vrednotiti in ustvariti: detektiv (iskanje napak v besedilu ali rubriki), sodnik (razvrščanje in presojanje rešitev), arhitekt (sestavljanje povratne informacije, pisanje nalog, kriterijev in rubrik). Novi tipi dejavnosti: `hot` (klik na napake), `grid` (preglednica specifikacij po ravneh), `compose` (sestavljanje povratne informacije).
- **Zemljevid znanja.** Krožni prikaz vseh dokazov: izseki so dnevi, obroči ravni revidirane Bloomove taksonomije, barva zvezde pa pove, kako je šlo. Pod njim so napredek po temah, predlog naslednjega koraka in seznam za ponovitev.

## Vsebina paketa

- `index.html` – celotna igra (besedila, slog in programska koda v eni datoteki)
- `img/` – sličice iz stripov (WebP)

## Zagon

**GitHub Pages (priporočeno, potrebno za snemanje):**
1. Na GitHubu ustvarite nov javni repozitorij, npr. `koda-za-izpit`.
2. Naložite `index.html`, `README.md` in celotno mapo `img/` (Add file → Upload files).
3. Settings → Pages → Build and deployment → Source: *Deploy from a branch*, Branch: `main`, mapa `/ (root)` → Save.
4. Po minuti ali dveh je igra na naslovu `https://<uporabniško-ime>.github.io/koda-za-izpit/`.

**Lokalno:** odprite `index.html` v brskalniku. Igra deluje brez strežnika, snemanje pa je zanesljivo le prek naslova https (GitHub Pages).

**Spletna učilnica (Moodle):** najbolje dodajte povezavo na GitHub Pages. Datoteka, naložena v Moodle, deluje, mikrofon pa je lahko v okvirju Moodla onemogočen.

## Snemanje in prepis govora

- Pretvorba govora v besedilo (slovenščina) deluje v **Chromu in Edgu** na računalniku. Firefox je nima; tam se naredi le zvočni posnetek, odgovor pa študent zapiše sam. Safari jo podpira le delno.
- Mikrofon se vklopi šele ob kliku na »Povej na glas«; brskalnik prvič vpraša za dovoljenje.
- Chrome in Edge govor pretvarjata prek spletne storitve ponudnika brskalnika (Google oz. Microsoft). Zato je potrebna internetna povezava. To je navedeno tudi v igri.
- Če snemanje ni mogoče, je vedno na voljo »Zapišem odgovor« ali »Brez snemanja: pokaži ključne točke«.

## Urejanje vsebine

Besedila so v `index.html` v podatkih `GOALS`, `DIGITS`, `CH` (en zapis za vsak dan: koraki, kriteriji uspešnosti, naslednji koraki, izpitna vprašanja) in `PLUS` (mojstrski izzivi). Vsak korak z oznako `bl` (1–6) je zvezda na zemljevidu znanja na tej ravni. Vrste korakov: `story`, `choice`, `multi`, `sort`, `rubfix`, `order`, `parsons`, `seq`, `cloze`, `write`, `bubble`, `rubric`, `unlock`, `judge`, `agree`, `hot`, `grid`, `compose`.

## Zasebnost

Napredek (ime, samovrednotenja, prepisi in zapisani odgovori) se shranjuje le v brskalniku na napravi študenta (localStorage). Zvočni posnetek ostane le v odprtem zavihku in se ne shrani. Igra sama ničesar ne pošilja na strežnik; izjema je pretvorba govora v besedilo, ki jo opravi brskalnik (glej zgoraj). Gumb »Izbriši napredek« je v mapi dokazov.

## Avtorstvo

Didaktika računalništva s prakso · doc. dr. Alenka Žerovnik · CC BY-NC-SA.
Ilustracije v stripih so izdelane z NotebookLM in strokovno popravljene.

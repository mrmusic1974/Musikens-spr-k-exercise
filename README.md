# Nottränaren

Ett litet webbaserat övningsverktyg för musikundervisningen (årskurs 5–6):
träna tonnamn, notvärden, taktmatte och gitarrtabulatur i korta rundor
med 10 frågor, poäng och serie-räknare. Rekord sparas i webbläsaren
(localStorage), ingen inloggning behövs.

## Spellägen

1. **Tonnamn på piano** – en tangent lyser upp på ett tvåoktavigt piano.
   Först vita tangenter, sedan även svarta med ♯ och ♭. Tonen spelas upp.
2. **Tonnamn i G-klav** – en not i notsystemet (C4–C6, med hjälplinjer).
   G-klaven är handritad som SVG med spiralen runt G-linjen.
3. **Notvärden** – helnot till åttondelsnot, motsvarande pauser och
   punkterade noter (värdet anges i fyrtakt, 4/4) (punkterad halvnot = 3 slag, punkterad
   fjärdedelsnot = 1½ slag, punkterad åttondelsnot = ¾ slag).
4. **Taktmatte i 4/4** – bara fyrtakt. Räkna slag i takten, räkna ut
   hur mycket som fattas, eller välj noten/pausen som fyller takten.
   Fem nivåer: halv- + fjärdedelsnoter → pauser → åttondelar →
   punkterade noter → allt blandat i tätare takter. Tre rätt i rad
   ger nivå upp, två fel i rad ger nivå ner. Siffror under symbolerna
   visar slagvärdet på nivå 1–3 och försvinner på nivå 4–5.
   Nivån sparas mellan rundor.
5. **Tabulatur** – läs gitarrtab (E A D G B e) och klicka på rätt
   sträng och band (0–12, mest 0–5) på gitarrhalsen.

Internationell notation används genomgående: B♭ och B.

## Teknik

En enda statisk `index.html`, inget byggsteg, inga externa filer.
Ljud syntetiseras med Web Audio. Fungerar direkt i Chrome på Chromebook.

Logiken (tonnamn ↔ MIDI, notsystemets positioner, tabulatur,
notvärden, taktbyggen, nivålogik) är verifierad med Node:
~994 000 kontroller över simulerade frågor i alla lägen och nivåer,
plus ett DOM-röktest som spelar igenom alla fem lägen.

## Publicering

Skapa ett tomt publikt repo `Nottranaren` på GitHub, pusha
`index.html` (och denna README) till `main` och slå på GitHub Pages
(Settings → Pages → Deploy from a branch → `main` / root).
Verktyget hamnar då på https://mrmusic1974.github.io/Nottranaren/

# bryn1/spel — Sibbamala spel

Spelhubben för Sibbamala-barnen. En svensk startsida som samlar familjens egna
spel; den publiceras på **https://sibbamala.com/spel/** via vm106-reconcilerns
publika repo-lane (samma lane som `escape`, `noa` och `clonecraft`).

Owner-önskan 2026-12-09 (web UI, verbatim): *"I would like to have a
sibbamala.com/spel index page for noa/boo knight, skolflykt, escape and rosa
rummet that is attached in this prompt. It could be it's own repo to keep track
of the games. suggestion for repo name is bryn1/spel. Other repos (like boo
night or vampire survivor) should be hostable and reachable from this index
aswell, if they are already hosted."*

## filer

| fil | roll |
|---|---|
| `index.html` | själva hubben — 6 spelkort, ett enda HTML-fil, ingen build |
| `rosa-rummet.html` | spelet "Mardrömmen i det Rosa Rummet", kopierat **byte-identiskt** från ägarens bilaga (sha256 `7c66635b70cba8c5cd1446bd53827208a63fbe197206568a85f5d3638a068513`) — aldrig redigerat |
| `hosting.yaml` | vm106-hostingdeklaration (strikt JSON; kommentarer bara i `_comment`) |
| `LEDGER.md` | kortraden för detta repo |

## layoutbeslut (varför spelet ligger platt i rot)

`rosa-rummet.html` ligger **platt i repots rot**, och kort 5 länkar den som
systersidan `href="rosa-rummet.html"`. Varför: nginx server den speglade
`apps/spel` under `/spel/`, så en systers-relativ länk resolve:ar korrekt på
`sibbamala.com/spel/rosa-rummet.html`; `hosting.yaml:s mirror.include` är en
allowlist (`/index.html`, `/rosa-rummet.html`) så inga andra filer föl med ut,
och mirror.py:s cache-bust skriver om just den lokala länken med `?v=<sha8>`.

## lägga till ett spel — två sorters

1. **Spelet bor i den här repot:** lägg spelets HTML-fil i rot, kopiera ett
   `<a class="card">`-block i `index.html` (ikon, titel, beskrivning,
   relativ länk), **och** lägg filen i `hosting.yaml:s `mirror.include` —
   utan den speglar den inte och länken blir 404.
2. **Spelet hostas redan någon annanstans på sibbamala.com (eget repo):**
   kopiera bara ett kortblock med `href="https://sibbamala.com/<namn>/"`.
   Kontrollera först att spelet faktiskt är live.

Länka **bara** spel som verkligen är hostade. Inga "coming soon"-kort: ett
spel som ännu inte är hostat får en rad i listan nedan, aldrig ett kort.

## kandidater — ännu inte hostade

Hostbara senare; **inga index-länkar förrän de är live** (MC 13281):

- bryn1/hollow-dawn-3d (3D-versionen — ej samma spel som Hollow Dawn som är live nedan)
- bryn1/gatewardens
- bryn1/Last-animal
- bryn1/babayaga

## live — redan hostat på sibbamala.com (eget repo)

Nådda från index med en länk enligt punkt 2 ovan:

- Hollow Dawn — **LIVE på https://sibbamala.com/hollow-dawn/** (top-down-arena,
  överlev monstervågor, poängtavla). Kort i index sedan MC 13310.

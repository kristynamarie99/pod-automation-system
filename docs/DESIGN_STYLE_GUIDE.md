# POD Design Style Guide — "Geometric Retro"

**Status:** actief  
**Versie:** 1.0  
**Geldt voor:** AI-designgeneratie, kleurplaatbundels en POD-producten (t-shirts, mokken, posters, tassen)  
**Bron van waarheid:** dit document plus het style block in de `Enhance Prompt`-node van `n8n-workflows/03-design-generation.json`

## 1. Doel

Deze gids legt een originele visuele taal vast voor de POD-pipeline. De inspiratie komt uit de conventies van succesvolle Etsy-kleurplaatbundels (heldere lijntekeningen, sterke silhouetten, bundelconsistentie) en de twee gevalideerde testontwerpen (geometrische vos en retro zonsondergang). De gids kopieert geen bestaande shop, illustratie of titel.

De signatuur heet **Geometric Retro**: mid-century geometrie, platte vector- en paper-cut-vormen, een warm beperkt palet en een subtiele bedrukte-papiertextuur.

## 2. Het idee

- **Geometrie eerst.** Reduceer elk onderwerp tot enkele zelfverzekerde vormen. Als het op 64 px niet als silhouet herkenbaar is, verder vereenvoudigen.
- **Warme nostalgie, moderne discipline.** Retro kleuren en zonne-/boogmotieven, maar met veel rust en negatieve ruimte.
- **Twee outputs, één DNA.** Kleurplaten en POD-producten delen dezelfde vormentaal; alleen de kleur-, achtergrond- en lijnregels verschillen.
- **Origineel, niet geleend.** Gebruik categorieconventies, nooit de exacte composities, personages of titels van een concurrent.

## 3. Visuele principes

1. **Silhouet vóór detail.** Eén duidelijk focusonderwerp; geen concurrerende elementen.
2. **Geometrische reductie.** Cirkels, bogen, driehoeken, banden en afgeronde rechthoeken. Geen schilderachtige randen.
3. **Beperkt palet.** Maximaal 4–6 kleuren voor POD; puur zwart op wit voor kleurplaten.
4. **Gecontroleerde textuur.** Subtiele paper grain (3–6% opacity), eventueel halftone-stippen. Geen grunge, geen fotorealisme.
5. **Printveiligheid.** Scherpe randen, egale vlakken, veilige marges, geen per ongeluk gegenereerde tekst of watermerken.

## 4. Kleursysteem

### Kernpalet (POD)

| Naam | Hex | Gebruik |
|---|---|---|
| Deep Teal | `#0F4C5C` | Anker, achtergronden, schaduwen |
| Burnt Orange | `#D9622B` | Primair accent, zonnen, focusvormen |
| Mustard | `#E3A72F` | Secundair accent, highlights |
| Cream | `#F4E9D8` | Papier/achtergrond, negatieve ruimte |
| Charcoal | `#1F2421` | Outlines, type, diep contrast |
| Coral (optioneel) | `#E76F51` | Alleen klein accent |

### Dusk-variant

Vervang cream door charcoal en gebruik teal/coral als lichtaccenten. Houd dezelfde 4–6 kleuren aan.

### Kleurplaatprofiel

- Lijn: `#111111` (bijna-zwart)
- Achtergrond: `#FFFFFF`
- Geen grijstinten, geen gradients, geen shading. Alleen gesloten vormen.

## 5. Vorm- en lijntaal

- **POD:** vormen met schone randen; 2–3 dieptelagen via offset paper-cut-schaduwen, niet via gradients.
- **Kleurplaat:** gelijkmatige lijndikte (ongeveer 3–4 px op 1024 px), afgeronde verbindingen, geen open vormen.
- **Terugkerende motieven:** zonneburst/boog, gelaagde horizonbanden, geometrische flora en fauna, cirkelbadge als kader.
- **Vermijden:** haarlijnen, schetslijnen, te veel detail, 3D-rendering, neon, grunge, collage.

## 6. Compositie

- Gecentreerd of bewust symmetrisch.
- 20–30% negatieve ruimte rond het onderwerp.
- Eén focuspunt; secundaire elementen ondersteunen, concurreren niet.
- Voor badges: cirkelkader, 8–12 zonnestralen, onderwerp binnenin.
- Voor apparel: onderwerp vult 60–70% van het printvlak, gecentreerd op de borst.
- Voor posters: sterke boven/onder-hiërarchie, ruime marges.

## 7. Typografie (alleen als tekst gevraagd is)

- Headline: geometrische sans (Archivo, Futura, Avenir), all caps of small caps.
- Accent: retro serif (Recoleta, Cooper) voor korte frases.
- Maximaal 6 woorden per ontwerp; geen lange alinea's.
- Laat het beeldmodel nooit zelf tekst verzinnen; voeg tekst in de eindlay-out toe.

## 8. Outputprofielen

### A. Kleurplaatbundel (digitale download)

- Canvas: A4 staand, 300 dpi (2480 × 3508 px) of vierkant 1024 px voor previews.
- Puur zwarte lijntekening op wit; geen shading.
- 50 pagina's per bundel, verdeeld over 4 PDF's (thema of moeilijkheid).
- Consistente marges, paginanummers optioneel, geen titeltekst in de illustratie zelf.
- Test: print op 100% A4; lijnen moeten duidelijk blijven.

### B. POD-product

- Printvlak: 4500 × 5400 px (Printify-standaard) of vector-equivalent.
- Transparante achtergrond, 4–6 kleuren, geen lijnen dunner dan 2 px.
- Houd 0,5 inch veilige marge tot de printrand.
- Mockup-klaar: sterk silhouet op zowel licht als donker textiel.

## 9. Promptformule

```
[onderwerp] + [Geometric Retro-stijlcues] + [compositie] + [palet] + [lijn/textuur] + [achtergrond] + [printbeperkingen] + [negatieve prompt]
```

Voorbeeld:

> A geometric retro fox head, reduced to clean angular polygons, centered symmetrical badge composition, deep teal / burnt orange / cream / charcoal palette, flat vector shapes with subtle paper grain and offset paper-cut shadow, transparent background, crisp print-ready edges, no text, no watermark, no photorealism, no 3D render.

## 10. Style block voor de AI-generator

Gebruik dit compacte blok in de `Enhance Prompt`-node:

> Geometric Retro: flat vector/paper-cut illustration, reduced geometry, strong readable silhouette, centered or symmetrical composition, 20–30% negative space, limited palette of deep teal #0F4C5C, burnt orange #D9622B, mustard #E3A72F, cream #F4E9D8, charcoal #1F2421, optional coral #E76F51, subtle paper grain, soft offset shadows, crisp print-ready edges, no photorealism, no 3D, no neon, no grunge, no watermark, no accidental text.

Voor kleurplaten: "pure black line art on white, closed shapes, even line weight, no shading, no gradients."

## 11. Standaard negatieve prompt

```
photorealism, 3D render, CGI, neon, grunge, distressed texture, watercolor bleed, sketchy lines, hairlines, gradients, rainbow palette, busy background, collage, stock-photo, watermark, signature, accidental text, extra limbs, deformed anatomy
```

## 12. Kwaliteitsrubric (10 punten)

| Criterium | Punten | Goed ziet eruit als |
|---|---|---|
| Silhouet en compositie | 2 | Eén duidelijk focusonderwerp, gebalanceerde negatieve ruimte |
| Paletnaleving | 2 | 4–6 kleuren uit het kernpalet; geen regenboogdrift |
| Printgereedheid | 2 | Scherpe randen, veilige marges, geen haarlijnen of artifacts |
| Stijlconsistentie en originaliteit | 2 | Herkenbaar Geometric Retro; geen kopie van een specifieke shop |
| Commerciële waarde | 2 | Werkt op een product of als kleurplaat; duidelijke use case |

**Goedgekeurd:** score ≥ 7 en geen kritieke printveiligheidsfout.

## 13. Do / Don't

| Do | Don't |
|---|---|
| Reduceer tot 3–5 vormen per onderwerp | Kopieer de exacte layout of personages van een concurrent |
| Gebruik het kernpalet | Gebruik neon, pastelregenboog of meer dan 6 kleuren |
| Houd 20–30% negatieve ruimte | Vul elke hoek met detail |
| Voeg subtiele paper grain toe | Voeg zware grunge of fotorealistische textuur toe |
| Test op thumbnailformaat | Vertrouw op fijn detail om het ontwerp te dragen |
| Houd kleurplaten puur zwart/wit | Gebruik grijstinten of gradients in kleurplaten |

## 14. Originaliteitsregels

- De referentielisting is een categoriebenchmark, geen template.
- Reproduceer de exacte winterse scènes, titels of paginacomposities niet.
- Elke bundel krijgt één **signatuurmotief** en één **paletmodus** (Day of Dusk) om herkenning op te bouwen.
- Leg per ontwerp een herkomstnotitie vast in Airtable (`prompt` en `enhanced_prompt`; voeg `style_version` toe zodra het schema dat ondersteunt).

## 15. Versiebeheer

- `style_version: 1.0` in het designrecord.
- Elke wijziging aan palet, motieven of outputregels verhoogt de minorversie.
- Het style block in `Enhance Prompt` en dit document moeten synchroon blijven.


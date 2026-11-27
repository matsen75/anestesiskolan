# Anestesiskolan

Kurser och fallsimulatorer i anestesi, samlade i en installerbar webbapp.

Öppna: https://matsen75.github.io/anestesiskolan/

| Sida | Innehåll |
|---|---|
| `index.html` | Startsida |
| `vatska.html` | Perioperativ vätskeskola |
| `ventilation.html` | Respirationsfysiologi och ventilatorn |
| `fall.html` | Fallsimulator: blödning och ventilation |

## Lägga till fall

- **Blödningsfall:** lägg till ett objekt i `CASES` i `fall.html` (sök på `const CASES=[`). Fälten `init`, `surg`, `events`, `facts` och `mapFb` styr förloppet och återkopplingen.
- **Ventilationsfall:** lägg till ett objekt i `VCASES` i `fall.html` (sök på `const VCASES=[`), med `set` (ventilatorinställningar), `init`, `update` och `fb`.

Fallen dyker upp automatiskt i listorna. Höj `CACHE` i `sw.js` när du lägger till nya filer.

## Installera

Öppna länken i mobilen och välj "Lägg till på hemskärmen" (Safari: dela-knappen; Chrome: menyn ⋮ → Installera app).

Utbildningsmaterial. Modellerna är förenklade; följ lokala PM.

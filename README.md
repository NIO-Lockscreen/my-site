# Davis D – nettside

Statisk side (`index.html`) uten byggesteg. Ligger på Vercel og publiseres når `main` oppdateres.

## Apper og hylla

Prislisten i seksjonen `#apps` er kilden til alt: hver `<li class="app">` blir både en rad i listen og en boks på hylla øverst, og tellerne («9 apps are live») regnes ut fra radene. En ny app legges derfor inn ett sted:

| Felt på raden | Betydning |
| --- | --- |
| `data-cat` | Filtrene appen hører til: `ios`, `game`, `health`, `tools`. |
| `data-lines` | Navnet på boksen, delt i linjer med `\|`. |
| `data-art` | Tegningen på forsiden. `wave` viser til `<symbol id="art-wave">` øverst i `index.html` (200×300). |
| `data-box` | Høyde i forhold til bredde, og størrelse på hylla: `1.6 .95`. |
| `--c`, `--on` | Farge på boksen og teksten på den. |

En app uten pris ennå får `<p class="app-price price is-word">Soon</p>`. Lenker til App Store må ha `class="store"` for å telles med.

QR-koden på boksen til QR Code Generator er ekte og peker til appen. Endres adressen, må koden tegnes på nytt.

Skriftene (Archivo og Schibsted Grotesk, begge under SIL Open Font License) ligger i `assets/fonts`, så siden ikke henter noe fra Google.

## Transparent Mode

Seksjonen `#transparent` på forsiden og mini-termometeret nederst på første skjerm henter alt fra én fil: **`transparent-mode.json`**. Ingen beløp står i HTML eller JavaScript.

```json
{
  "costOre": 110000,
  "updated": "2026-12-10",
  "paypalUrl": "https://paypal.me/daiwiz",
  "tips": []
}
```

| Felt | Betydning |
| --- | --- |
| `costOre` | Kostnadene i øre. 110000 = 1 100 kr. |
| `updated` | Datoen du sist førte noe (`ÅÅÅÅ-MM-DD`). Vises som «Last updated». Siden bruker den nyeste av denne og datoene i `tips`, aldri dagens dato. |
| `paypalUrl` | Lenken bak tipsknappen. Må være en `https://`-lenke til `paypal.me` eller `paypal.com`. Er den tom eller feil, vises ingen knapp, bare «The tip button is coming soon». |
| `tips` | Én rad per tips som faktisk er mottatt. |
| `appStoreEstimatedUsdCents` | Valgfritt anslag i amerikanske cent (100 = US$1). Visningen er separat og påvirker ikke netto eller termometer. Fjern feltet når anslaget ikke lenger er aktuelt. |

Hvert tips:

| Felt | Betydning |
| --- | --- |
| `date` | Datoen pengene kom inn (`ÅÅÅÅ-MM-DD`). |
| `grossOre` | Brutto i NOK-øre. |
| `feeOre` | Alt PayPal tok i NOK-øre, inkludert vekslingspåslag. |
| `status` | Valgfri. Utelatt betyr `"received"`. `"pending"` og `"refunded"` telles ikke og vises ikke. |

Regnestykket på siden er: tips brutto − PayPal-gebyrer − kostnader = netto.

> **Filen er offentlig.** Skriv aldri navn, e-post, PayPal-ID, transaksjons-ID eller meldinger fra giveren inn i den. Tips vises anonymt, med bare beløp og dato.

### Registrere et mottatt tips

1. Vent til PayPal viser betalingen som fullført. Ventende betalinger føres ikke.
2. Åpne transaksjonen i PayPal og finn brutto, gebyr og netto **i NOK**.
   - Kom tipset i en annen valuta og du vekslet det: bruk NOK-beløpet som faktisk landet på kontoen. Sett `grossOre` til brutto omregnet med kursen PayPal brukte, og `feeOre` til forskjellen. Da blir `grossOre − feeOre` nøyaktig det du satt igjen med.
3. Legg til en rad nederst i `tips` og oppdater `updated`:

```json
{
  "costOre": 110000,
  "updated": "2026-12-14",
  "paypalUrl": "https://paypal.me/daiwiz",
  "tips": [
    { "date": "2026-12-14", "grossOre": 10000, "feeOre": 500 }
  ]
}
```

Dette eksempelet er bare til illustrasjon. Live-filen skal bare inneholde ekte tips.

Rekkefølgen i lista spiller ingen rolle, siden siden sorterer nyeste først. Husk komma mellom radene.

### Korrigere en refusjon

Ikke slett raden. Legg til `"status": "refunded"` og oppdater `updated`:

```json
{ "date": "2026-12-14", "grossOre": 10000, "feeOre": 500, "status": "refunded" }
```

Tipset forsvinner fra summen og fra «Latest tips». Hvis du har ført feil beløp, retter du bare tallene.

### Publisere

1. Rediger `transparent-mode.json` på `main`, for eksempel med blyantikonet på GitHub.
2. Commit. Vercel publiserer automatisk etter et minutt eller to.
3. Åpne siden og sjekk tallet. Er filen ugyldig, viser seksjonen «Couldn’t load the numbers» og konsollen sier hvorfor. Ugyldige enkeltrader hoppes over med en advarsel i konsollen.

### Feiringen

- Netto akkurat 0 kr gir «Break-even!» med en liten gnistregn.
- Når netto passerer 0 kr, sprekker toppen og det kommer konfetti. Dette skjer én gang per nettleser, og huskes i `localStorage`. Senere besøk viser bare tilstanden «In the black!» med sprukket topp. Faller netto under null igjen, glemmes det, så neste passering feires på nytt.
- Når netto passerer +1 000 kr, rister termometeret, glasset knuses, og en grønn søyle skyter ut av toppen og treffer kanten øverst på skjermen. Kanten lyser grønt, det spruter, og konfetti faller ned. Etterpå faller søylen tilbake i røret. Også dette skjer én gang per nettleser (egen nøkkel i `localStorage`) og glemmes hvis netto faller til +1 000 kr eller lavere. Senere besøk viser en rolig, pulserende grønn glød på toppen. Grensen står som `OVER_ORE` i `index.html`.
- Animasjonen starter først når hele termometeret er på skjermen, ikke mens man fortsatt scroller mot det.
- Med «redusert bevegelse» slått på vises samme tall og tilstander uten animasjon.

### Testmodus

Trykk **Q** på tastaturet for å slå på testmodus. Siden scroller til termometeret og viser et tydelig «Test mode»-banner. Hvert nytt trykk på Q legger til et simulert tips på 100 kr, så du kan se måleren fylles, «Break-even!» ved 0 kr, eksplosjonen over 0 kr og den grønne søylen over +1 000 kr (etter 22 simulerte tips). **Esc** eller «Exit test mode» henter tilbake de ekte tallene.

Testmodus finnes bare i nettleseren til den som trykker. Ingenting lagres, datafilen endres ikke, «Latest tips» viser bare ekte tips, og feiringen som huskes per nettleser påvirkes ikke.

### Teste lokalt

```bash
python3 -m http.server 8000
```

Åpne `http://localhost:8000`. Siden må serveres over HTTP, fordi `file://` ikke kan hente JSON-filen. Vil du prøve andre tall, endre filen lokalt og sett den tilbake før du committer, så ingen testtips havner i produksjon.

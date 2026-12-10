# Davis D – nettside

Statisk side (`index.html`) uten byggesteg. Ligger på Vercel og publiseres når `main` oppdateres.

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
| `updated` | Datoen du sist førte noe (`ÅÅÅÅ-MM-DD`). Vises som «Sist oppdatert». Siden bruker den nyeste av denne og datoene i `tips`, aldri dagens dato. |
| `paypalUrl` | Lenken bak tipsknappen. Må være en `https://`-lenke til `paypal.me` eller `paypal.com`. Er den tom eller feil, vises ingen knapp, bare «Tipsknappen kommer snart». |
| `tips` | Én rad per tips som faktisk er mottatt. |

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

Tipset forsvinner fra summen og fra «Siste tips». Hvis du har ført feil beløp, retter du bare tallene.

### Publisere

1. Rediger `transparent-mode.json` på `main`, for eksempel med blyantikonet på GitHub.
2. Commit. Vercel publiserer automatisk etter et minutt eller to.
3. Åpne siden og sjekk tallet. Er filen ugyldig, viser seksjonen «Klarte ikke å hente tallene» og konsollen sier hvorfor. Ugyldige enkeltrader hoppes over med en advarsel i konsollen.

### Feiringen

- Netto akkurat 0 kr gir «I null!» med en liten gnistregn.
- Når netto passerer 0 kr, sprekker toppen og det kommer konfetti. Dette skjer én gang per nettleser, og huskes i `localStorage`. Senere besøk viser bare tilstanden «I pluss!» med sprukket topp. Faller netto under null igjen, glemmes det, så neste passering feires på nytt.
- Med «redusert bevegelse» slått på vises samme tall og tilstander uten animasjon.

### Teste lokalt

```bash
python3 -m http.server 8000
```

Åpne `http://localhost:8000`. Siden må serveres over HTTP, fordi `file://` ikke kan hente JSON-filen. Vil du prøve andre tall, endre filen lokalt og sett den tilbake før du committer, så ingen testtips havner i produksjon.

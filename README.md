# Trafikresan

Tolv trafiksituationer för åk 1–3: tryck på det du gör för att komma fram säkert – rätt svar ger en stjärna, fel svar en ny chans och en förklaring.

![Trafikresan](public/kort.png)

**Spela:** https://trafikresan.skolappar.org · **På Skolappar:** [skolappar.org/app/trafikresan](https://www.skolappar.org/app/trafikresan) · öppen källkod (MIT)

## Om appen

Trafikresan tränar trafikvett i samhällskunskap åk 1–3 (SH.1-3.1.5). Kotten går till skolan och varje plats längs vägen är en situation: ett övergångsställe med en bil som kommer, ett trafikljus, en grusväg utan trottoar, cykeln hemma, parkerade bilar, mörkret, mobilen i handen, bilbältet, bussen som stannat, övergångsstället med cykeln, bollen som rullar ut och hörlurarna nära vägen.

Frågan skrivs kort och läses upp, och barnet trycker på en av två stora brickor med bild och ett ord. Rätt val ger en grön ram, en stjärna och en förklaring som både skrivs och läses upp. Fel val kostar ingen stjärna: brickan skakas, en tipsmening visas, och efter två försök pulserar rätt bricka. Tre nivåer med fyra situationer vardera, tolv stjärnor och en resa som tar slut – inga liv, ingen klocka, ingen förlorad omgång.

Allt ritas i canvas, inga bildfiler eller externa resurser. Varje mening finns som färdig mp3-fil (sv-SE), så appen fungerar även när plattan är mutad – då finns texten kvar på skärmen. Fakta är hämtad från Trafikförordningen 7 kap. 1 §, Transportstyrelsen och NTF; källorna står på startskärmen tillsammans med Lgr22-punkten.

## Läroplanen

Trafikresan följer Lgr22 och tränar det här centrala innehållet:

- **Samhällskunskap, åk 1–3 – Att leva tillsammans:** Trafikregler och hur man beter sig i trafiken på ett säkert sätt. (SH.1-3.1.5)

## Om Skolappar

Trafikresan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Trafikresan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

Det finns också en `Dockerfile` för att köra appen i en container.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

# Kotten och mönstret

En rad brickor följer ett mönster. Peka på brickan som kommer sedan: ett mer varje gång, ett mindre, eller samma former igen. Tre nivåer med talföljder.

![Kotten och mönstret](public/kort.png)

**Spela:** https://kottenmonstret.skolappar.org · **På Skolappar:** [skolappar.org/app/kottenmonstret](https://www.skolappar.org/app/kottenmonstret) · öppen källkod (MIT)

## Om appen

Kotten och mönstret tränar talföljder och geometriska mönster i matematik åk 1–3. Varje runda är en rad brickor som följer en regel, och barnet pekar på den bricka som kommer sedan bland tre alternativ – två tryck, ingen dragning, inget måste läsas.

Tyngdpunkten ligger på talföljder, det som Mönsterbanan inte gör: antalet i brickan ändras lika mycket varje steg. Nivå 1 växer med ett om gången (2, 3, 4 …) och blandar in en enkel upprepning som första steg. Nivå 2 är rena talföljder uppåt och nedåt, ett eller två steg i taget (1, 3, 5, 7 … och 10, 8, 6, 4 …). Nivå 3 blandar en växande rad med fast form och en rad där både formen växlar och antalet ökar – då måste barnet hålla två regler i huvudet samtidigt.

Efter varje svar sägs och skrivs regeln: ”Ett mer varje gång.”, ”Två mindre varje gång.”, ”Formen växlar och ett mer varje gång.” Det är beskrivningen som är målet i kunskapskravet, inte bara nästa bricka. Fel svar kostar inget: Kotten funderar, raden står kvar, barnet får en ny chans, och efter två försök pulserar rätt bricka medan regeln sägs. Tio uppgifter per nivå, tre nivåer, en stjärna per uppgift som klarats utan hjälp – 30 stjärnor som barnet kan visa hemma.

Allt ritas i kod (former, brickor, Kotten), rösten ligger som färdiga mp3-filer, och appen fungerar helt utan ljud eftersom frågan och regeln också står skrivna. Ingen inloggning, inga annonser, inga länkar ut, inga personuppgifter.

## Läroplanen

Kotten och mönstret följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 1–3 – Algebra:** Enkla mönster i talföljder och enkla geometriska mönster samt hur de konstrueras, beskrivs och uttrycks. (MA.1-3.2.3)

## Om Skolappar

Kotten och mönstret är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Kotten och mönstret körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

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

# Jimmie Kiorpanagiotis – E-portfolio

Jag läser civilingenjör i informationsteknik på KTH (CINTE) och bor i Solna. Det jag tycker är roligast är att bygga saker som faktiskt används och att jobba med data för att se vad som fungerar och inte.

- E-post: jimmieki@kth.se
- LinkedIn: https://www.linkedin.com/in/jimmie-k/

## Skyltplattformen (mitt eget företag, Synlig Lokalt)

Sedan augusti 2026 bygger jag en tjänst för små butiker, som kaféer, restauranger och frisörer, som vill ha digitala skärmar men inte har tid eller pengar att göra innehållet själva. Butiken tar ett foto av en vara i mobilen och skriver ett par ord, sedan gör plattformen en färdig skylt till tv:n i butiken och ett inlägg till Instagram av samma bild. Den används av riktiga kunder i dag.

Det jag har byggt:

- **En mobilapp för kunden** (React) där man fotar, väljer och godkänner skyltar.
- **En skärmklient** som körs på tv:n i butiken. Den sparar skyltarna lokalt så att den fortsätter visa något även när nätet strular.
- **Ett API i Node/TypeScript** som gör om kundens foto till en skylt i 1920×1080 och till inlägg i olika format.
- **En databas i PostgreSQL (Supabase)** med regler så att varje butik bara kommer åt sin egen data.
- **Automatiska tester** för de viktigaste delarna.

Jag har använt AI-verktyget Claude Code mycket när jag skrivit koden. Kraven, hur systemet hänger ihop och vad som ska testas har jag bestämt själv, och jag har fått sätta mig in i ganska mycket för att kunna felsöka när något inte funkar ute hos en kund.

**Ett exempel på hur jag använt data:** Plattformen hade 33 olika utseenden för skyltar. När jag räknade i databasen vilka butikerna faktiskt använde var det bara 9. Det använde jag när jag rensade bland dem. Jag tog bort 7 utseenden, bland annat några som andra gjorde bättre och ett som klippte av långa ord. Nu blir det enklare för kunderna att välja.

### Det här kan du titta på

- [`spellista/`](./spellista/) – koden som avgör vad en skärm ska visa just nu, med tester. Den förklaras i en egen README.
- [`bilder/`](./bilder/) – alla skyltutseenden ritade för en restaurang och en frisör. Samma kod ritar kundernas riktiga skyltar.

Resten av koden ligger inte publikt eftersom den är företagets produkt.

![Skyltar för en restaurang](./bilder/skyltar-restaurang.jpg)

## Från tidigare jobb

På CG Communication / Fem Sverige (2022–pågående) och Grekisk Livs (2024–2025) har jag jobbat med försäljningsdata i Power BI, SQL, Python och Excel, bland annat en dashboard som kortade rapporteringen från ungefär två timmar till tio minuter. Den koden och datan tillhör arbetsgivarna, så den kan jag inte visa här.

## Kunskaper

Python, SQL, TypeScript/JavaScript, React, Java, C, Power BI, PostgreSQL och Git.

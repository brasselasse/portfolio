---
title: AImonkey
headline: AImonkey – guiden till AI på svenska som inte fanns.
summary: Jag letade efter en sajt som samlade AI-nyheter och verktyg på svenska – och en promptgenerator som hjälper vanliga användare att komma igång. Den fanns inte. Så jag byggde den – och driver den i dag tillsammans med mitt AI-team.
type: eget projekt
year: "2026"
role: Grundare – idé, design, bygge och drift
delivered: Idé, varumärke, design, Webflow, CMS, SEO, innehåll, drift
url: https://www.aimonkey.se
cover: /img/aimonkey-omslag.webp
coverAlt: AImonkeys startsida på dator och mobil
seoTitle: "AImonkey – svensk AI-guide byggd i Webflow"
seoDescription: "Case: AImonkey, en svensk guide till AI med promptgenerator. Idé, design, bygge i Webflow, SEO och drift – över 5 000 % fler visningar i Google på åtta månader."
order: 1
flagship: true
chart: [aimonkey-search, aimonkey-ai]
stats:
  - { value: "490+", label: "prompter i biblioteket" }
  - { value: "60+", label: "ai-mallar" }
  - { value: "17", label: "färdiga flöden" }
  - { value: "200+", label: "förklarade ai-termer" }
---

## Två luckor på svenska

AI-verktygen utvecklas varje vecka, men nästan allt skrivs på engelska och riktar sig till redan insatta. För en svensk småföretagare eller nybörjare fanns ingen samlad plats för nyheter, verktyg och handfasta guider.

Den andra luckan var själva användningen: många vet inte hur man formulerar en bra prompt. Det saknades ett enkelt verktyg som hjälper användaren att ställa rätt fråga till AI:n.

## En AI-djungel med en guide

AImonkey samlar allt på ett ställe, sorterat efter vem du är och vad du vill göra. Apan är guiden genom djungeln – lekfull, men med innehåll som går att använda direkt.

- **Promptgeneratorn** hjälper användaren att bygga en bra prompt steg för steg.
- **Promptbiblioteket** har närmare 500 färdiga prompter att kopiera för vardagliga uppgifter, och 17 färdiga flöden för större uppgifter.
- **AI-mallar** – över 60 guidade upplägg, till exempel landningssidor, KPI-rapporter och AI-policyer.
- **Artiklar och nyheter** – nybörjarguider, jämförelser och veckans AI-nyheter.
- **Verktygsguider** för ChatGPT, Claude, Gemini, Grok med flera.
- **AI-termer** – en svensk ordlista med drygt 200 förklarade begrepp.
- **Målgruppssidor** för nybörjare, marknadsföring, produktivitet, skapande och småföretag.
- **Nyhetsbrev** med det senaste om AI.

![Promptgeneratorn på AImonkey: skriv eller prata in vad du vill ha hjälp med, eller välj ett exempel, så bygger apan prompten i tre steg](/img/aimonkey-promptgenerator.webp)

## Promptgeneratorn – navet i sajten

Allt på AImonkey kretsar kring prompter. Tanken är enkel: de flesta får mediokra svar från AI för att de skickar mediokra prompter. Generatorn ser till att användaren aldrig missar de fyra sakerna som gör skillnad:

1. **Uppgift** – vad AI:n ska göra, konkret.
2. **Roll och ton** – vem AI:n ska vara och hur den ska låta.
3. **Underlag** – namn, siffror och text som AI:n behöver i stället för att gissa.
4. **Riktlinjer** – format, längd och regler för svaret.

Användaren skriver, pratar in eller väljer ett exempel på vad hen vill ha hjälp med – som om hen förklarade för en kollega. Efter ett valfritt steg för finjustering sätter generatorn ihop en färdig prompt att kopiera direkt in i ChatGPT, Claude eller Gemini. Det tar under en minut, är gratis och kräver ingen inloggning.

Generatorn står inte för sig själv. I artiklarna och i alla mallar ligger prompter i egna boxar, och med ett knapptryck öppnas prompten i generatorn för att anpassas. Läsaren går alltså från att läsa om ett problem till att ha en egen prompt som löser det – utan att lämna sajten.

## Apan som guide

Varumärket bygger på bilden av AI som en djungel och apan som den som visar vägen. Tonen är enkel och uppmuntrande – ”från noll till koll” – för att sänka tröskeln för den som aldrig använt AI.

Apan är en blå, fluffig 3D-figur med stora bruna ögon och en gul-grön neonkontur runt ansiktet – söt och pedagogisk snarare än realistisk. Konturen är nyckeln till hela paletten: djupt marinblått, grönt och solgult, där övergången från gult till grönt markerar det viktigaste på sidan, som ”AI-djungeln” och ”Promptgeneratorn”. Bakgrunderna är ljusa och luftiga, så att apan och innehållet får ta plats.

Rubrikerna är satta i Space Grotesk, som har en lätt teknisk känsla utan att bli kall, och brödtexten i Sora för läsbarhet på skärm. Rundade kort, pillerformade knappar och etiketter gör gränssnittet mjukt och inbjudande.

Apan är mer än en logotyp. Den syns i en egen bild till varje artikel, alltid i samma stil tack vare fasta bildprompter, och den har en egen röst: i rutan ”Apan tycker” ger den varje artikel och mall en kort, personlig kommentar.

![AImonkeys sida AI för nybörjare med apan som guide och illustrerade element](/img/aimonkey-nyborjare.webp)

## Webflow med ett CMS som skalar

Sajten är byggd i Webflow med ett sammankopplat CMS: artiklar, mallar, prompter, verktyg, termer och kategorier är egna samlingar som länkar till varandra. Varje ny artikel eller mall hamnar automatiskt på rätt målgruppssidor.

Promptgeneratorn, promptboxarna och kopiera-funktionerna i promptbiblioteket är byggda med egen kod ovanpå Webflow. Varje promptbox bär med sig sin prompt till generatorn, så att samma prompt kan användas som den är eller anpassas steg för steg.

Hur innehållsmodellen, CMS:et och skripten hänger ihop går jag igenom i blogginlägget [Så byggde jag AIMonkey](/blogg/sa-byggde-jag-aimonkey/).

## Byggd för att hittas

Innehållet svarar på det svenska användare faktiskt söker efter – nybörjarguider, jämförelser mellan AI-tjänster och förklaringar av begrepp. Ordlistan och artiklarna länkar till varandra, och varje målgrupp har en egen ingångssida. Strukturerad data ger recensionsstjärnor direkt i sökresultaten.

## Ett AI-team på en person

AImonkey drivs av mig och ett team av AI-agenter i Claude. Jag har skrivit ner sajtens regler – ton, språk, struktur, publicering – som instruktioner som varje agent följer, och kopplat Claude till Webflow, Search Console, GA4 och en ändringslogg.

Tolv schemalagda uppgifter sköter det löpande: nyheter, artiklar, mallar och ordlistetermer skrivs som utkast, språket och fakta granskas varje vecka, och en SEO-rapport föreslår och genomför förbättringar. Varje morgon får jag en brief som kontrollerar vad som faktiskt blivit klart och uppdaterar min att göra-lista.

Förbättringarna sker i loopar: varje ändring loggas med hypotes, mått och före-siffror, och utvärderas efter tre veckor. Det som fungerar upprepas, det som inte gör det slutar vi med.

AI:n publicerar aldrig själv. Jag är redaktör och produktägare – Claude är redaktionen.

## Åtta månader in

Sajten har varit live i drygt åtta månader. Innehållsbasen arbetar varje dag – och synligheten i Google har ökat med över 5 000 %.

### Tidiga signaler

- **+5 680 % visningar** i Google de senaste fyra veckorna jämfört med de fyra första hela veckorna. Klicken ökade med **5 012 %** under samma period.
- **Snittposition 9,8** de senaste fyra veckorna, ned från 18,1 i början av augusti – sajten har tagit sig in på Googles förstasida, och på mobilen ligger snittet på 8,7 sett över hela perioden.
- **Rätt publik:** 95&nbsp;% av visningarna kommer från Sverige.
- Topp tio på breda sökord: **”grok”** (plats 7,6), **”vilken ai är bäst”** (7,4), **”gemini”** (7,9) och **”cursor”** (8,9), via [Grok-guiden](https://www.aimonkey.se/ai-verktyg/grok) och [verktygsöversikten](https://www.aimonkey.se/ai-verktyg) – som ensam står för nästan en femtedel av sajtens klick.
- [Gratis eller betald AI?](https://www.aimonkey.se/artiklar/gratis-eller-betald-ai-nyborjare) rankar på plats 6,1, och [LinkedIn-mallen](https://www.aimonkey.se/ai-mallar/optimera-din-linkedin-profil-med-ai-den-kompletta-guiden-2026) får över 5&nbsp;% av dem som ser den i sök att klicka – över sju gånger sajtens snitt.
- [Promptgeneratorn](https://www.aimonkey.se/promptgeneratorn) – sajtens eget verktyg – klickas av 2,5&nbsp;% av dem som ser den i sök, mer än tre gånger sajtens snitt.
- Den strukturerade datan fungerar: **recensionsstjärnor** har visats vid drygt 5&nbsp;% av alla visningar i sökresultaten.

### Syns i AI-svaren

Google visar allt oftare AI-genererade svar högst upp i sökresultatet. Där behöver innehållet vara tydligt nog att citeras – och det är det.

- **+2 684 % visningar i Googles AI-svar** de senaste fyra veckorna jämfört med de fyra första hela veckorna i maj och juni. Klicken från AI-svaren ökade med **1 425 %**.
- AI-svaren motsvarar nu **14 %** av sajtens vanliga synlighet i Google, upp från 4 % i början av augusti.
- **AI-svaren ger klick:** 1,7&nbsp;% av dem som ser AIMonkey i ett AI-svar klickar sig vidare – mer än dubbelt så ofta som i vanlig sökning.
- [Verktygsöversikten](https://www.aimonkey.se/ai-verktyg) är den enskilda sida som syns mest även här, med en fjärdedel av AI-visningarna. Artiklarna står tillsammans för ytterligare en tredjedel.
- [Promptgeneratorn](https://www.aimonkey.se/promptgeneratorn) klickas av nästan 6&nbsp;% av dem som ser den i ett AI-svar.
- 97&nbsp;% av AI-visningarna kommer från Sverige.

### Härnäst

- Inloggning med sparade prompter och mallar
- Fler kategorisidor för specifika användare
- Samarbeten

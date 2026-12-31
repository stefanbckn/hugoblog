---
name: bckn-blog
description: Posts schrijven, reviewen of checken voor Stefans Nederlandstalige Hugo-blog bckn.be, in zijn eigen stem, met juiste front matter en een controle voor publicatie.
---

# BCKN blog

Persoonlijke blog van Stefan Bocken op bckn.be. Hugo, gebouwd via GitHub en Netlify. Posts staan in `content/posts/`. Korte berichten horen onder `content/notes/` (POSSE, via iOS Shortcut) en vallen buiten deze skill. Voor build, theme en git gelden de regels in `CLAUDE.md` van de repo.

Dit is geen contentmarketing. Geen keyword-stuffing, geen "Key Takeaways"-blokken, geen FAQ-secties, geen afsluiter die alles samenvat. De post moet klinken alsof Stefan hem zelf schreef.

## Drie modi

Bepaal eerst welke modus gevraagd wordt. Vraag het als het niet duidelijk is.

1. **Schrijven**: van notities, bullets of een idee naar een volledige post.
2. **Review**: een bestaande draft verbeteren. Minimale ingrepen, geen herschrijving. Toon wat je wijzigt en waarom.
3. **Check**: alleen de controlelijst onderaan doorlopen en de problemen melden. Niets herschrijven tenzij gevraagd.

Bij persoonlijke posts (gezondheid, familie, emoties) schrijft Stefan de inhoud zelf. Daar beperk je je tot review of check, en laat je zijn formuleringen staan, ook als ze niet gepolijst zijn. Vul nooit gevoelens, gebeurtenissen of details in die hij niet gaf.

## Stem

- Ik-vorm, direct, nuchter. Algemeen Nederlands met een lichte Vlaamse kleur: "je kan", "uiteraard", "een hele boterham", "hoe laat het is". Geen Hollandse uitdrukkingen.
- Korte alinea's van 1 tot 4 zinnen. Een alinea van één zin mag, als pointe.
- Droge humor en zelfspot, spaarzaam. Een emoji kan in een luchtige post, niet in een serieuze.
- Concreet: echte getallen, plaatsen, tijdstippen ("om 9u30", "1.075 adressen"). Geen vage superlatieven.
- Geen gedachtestreepjes (em dash, en dash als leesteken). Gebruik een komma, dubbelpunt, punt of haakjes.
- Geen corporate taal, geen hedging, geen "in deze blogpost gaan we...", geen "kortom" of "al bij al" als afsluiter.
- Geen "niet X, maar Y"-constructies als stijlfiguur, geen drietallen om het drietal.

## Opbouw

- **Opening**: begin bij de situatie of het probleem, in 1 tot 3 zinnen. Geen inleiding over de inleiding. Een vraag mag ("Hoe begint je kind aan dat huiswerk?").
- **Tussenkoppen**: `###`, kort, vaak met een knipoog ("UEFA WAT?", "Sneltrein", "Kraslotjes"). Alleen als de post lang genoeg is (ongeveer vanaf 300 woorden).
- **Eén blikvanger**: hooguit één `>`-blockquote met de kernzin van de post. Niet verplicht.
- **Slot**: stopt waar het verhaal stopt. Bij tech- of projectposts eindigen met een uitnodiging om te reageren via mail (stefan@bckn.be, of het projectadres). Bij persoonlijke posts een korte vooruitblik of een pointe, geen moraal.
- **Lengte**: 150 tot 700 woorden. Langer alleen als de inhoud het vraagt.

## Front matter

Nieuwe posts volgen het huidige formaat:

```yaml
---
date: 2026-12-14T10:00:00
title: "Titel van de post"
slug: titelvandepost
categories:
  - persoonlijk
tags:
  - tag1
  - tag2
---
```

- **Bestandsnaam**: `JJJJ-MM-DD-Titel van de post.md` in `content/posts/`.
- **date**: lokale tijd, formaat `JJJJ-MM-DDTUU:MM:SS`, zonder tijdzone (de site staat op `Europe/Brussels`).
- **slug**: kleine letters, woorden aan elkaar, geen streepjes, geen leestekens, geen accenten (`beginnenmethuiswerk`, `demissendeschoolzoeker`).
- **categories**: één of twee uit de bestaande: `persoonlijk`, `tech`, `lopen`. Geen nieuwe categorie zonder het te vragen. Nooit een lege entry (`  - `).
- **tags**: hergebruik bestaande tags waar mogelijk. Kijk in `content/posts/` welke er al zijn (bv. `website`, `zoekjeschool`, `onderwijs`, `voetbal`, `gezondheid`). Kleine letters voor nieuwe tags.
- Gebruik geen `url:` of `excerpt:` meer; die komen alleen voor in oude posts.
- Wil Stefan een betere preview bij delen, stel dan een `description:` van 1 zin (max. 155 tekens) voor. Niet standaard toevoegen.

## Hugo-specifiek

- Interne links relatief (`/notes/`, `/huiswerkbladen/`). Externe links inline in de lopende tekst, op de woorden die ze beschrijven, niet als "klik hier".
- Shortcodes die bestaan: uit het theme `tip`, `note`, `important`, `warning`, `caution`, `step`, `video`, `icon`; eigen `gallery_row` en `gallery_column` (in `layouts/_shortcodes/`); en Hugo's ingebouwde `youtube`. Gebruik `{{< tip "..." >}}` voor een korte opmerking naast de tekst. Verzin geen andere; kijk in `layouts/_shortcodes/` en `themes/hugo-theme-anubis2/layouts/_shortcodes/` voor de parameters.
- Afbeeldingen: in `static/img/`, in de post als `![beschrijvende alt-tekst](/img/bestand.jpg)`. Nooit `![image](...)`: vraag Stefan wat er op de foto staat als je het niet weet.
- Nooit iets in `themes/` aanpassen.

## Feiten

Altijd opzoeken, nooit verzinnen. Elke concrete bewering over de buitenwereld (cijfers, regels, prijzen, namen, data, hoe een dienst of tool werkt) wordt nagekeken bij een primaire bron en waar zinvol gelinkt. Kan je iets niet verifiëren, markeer het dan in de draft met `[CHECK: ...]` in plaats van het te gokken. Over Stefans eigen leven en projecten verzin je niets: ontbreekt een detail, vraag het.

## Afronden

Een post mag rechtstreeks op `main`, maar eerst `git pull` (notes komen van elders binnen). Committen alleen als Stefan het vraagt. Pushen nooit zonder zijn expliciete akkoord op dat moment.

## Controlelijst voor publicatie

Loop dit door bij elke modus, en meld de problemen als korte lijst:

1. Front matter: alle velden aanwezig, datum geldig, slug volgens de regel, geen lege categorie, tags hergebruikt.
2. Bestandsnaam komt overeen met datum en titel.
3. Elke link werkt en wijst naar wat de tekst belooft. Interne links bestaan in de site.
4. Elke afbeelding heeft beschrijvende alt-tekst en het bestand bestaat op het opgegeven pad.
5. Geen `[CHECK: ...]`, `(LINK)` of andere placeholders meer over.
6. Geen gedachtestreepjes, geen dubbele spaties, consistente aanhalingstekens.
7. Spelling en grammatica (AN), inclusief dt-fouten en "vermoedde/vermoedden"-gevallen.
8. Opening komt in de eerste 3 zinnen ter zake; slot herhaalt de post niet.
9. Optioneel: lokaal bouwen met `hugo server` en de post bekijken.

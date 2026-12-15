# Quiz Duel

Persoonlijk quizspel voor twee spelers op één telefoon, die om de beurt een vraag aan elkaar stellen. Het is een vanilla HTML/CSS/JS-webapp zonder backend en wordt vooral gebruikt als iOS standalone PWA (op het beginscherm van de iPhone gezet).

## Samenwerking

- **Communiceer in het Nederlands.** De gebruiker is geen ontwikkelaar van beroep. Geef bij git, deploy of tooling concrete stap-voor-stap-instructies en noem waar nuttig ook de route via de VSCode-interface.
- **Nooit zelf committen of pushen.** De gebruiker test eerst lokaal. Commit of push pas als daar expliciet om gevraagd wordt ("commit maar", "push maar"). Eerdere goedkeuring geldt niet voor latere keren. `git status` en `git diff` tonen mag altijd.
- **Ontwerp:** strak, modern en plat, in de bestaande donkere stijl. Stel geen grote stijlwijzigingen voor zonder dat erom gevraagd wordt. Skeuomorfe varianten zijn al geprobeerd en afgewezen. Verfijn binnen de huidige look en let op details: geen schuine kaarten, geen witte iOS-balken.
- **Inhoud:** quizvragen hoeven niet 100% perfect te zijn. Een paar betwistbare antwoorden maken het spel juist leuk. Lever gewoon, zonder excuses.

## Mapstructuur

- `app/`: alles wat GitHub Pages serveert (index.html, style.css, script.js, sw.js, manifest.json, icons/, games/).
- `app/games/`: één JSON-bestand per pakket. `index.json` bepaalt welke pakketten zichtbaar zijn en in welke volgorde (nieuwste eerst per modus). In `app/games/archive/` staan pakketten die uit de lijst zijn gehaald.
- `tools/validate-questions.py`: structurele controle. Controleert alleen pakketten die in index.json staan.
- `tools/smell-check.py <naam>`: zoekt hint-lekken en andere slechte patronen.
- `tools/examples.csv`: voorbeeldvragen die de gebruiker goed vindt, als stijlreferentie.
- `.claude/agents/`: quiz-builder-classic, quiz-builder-open, quiz-builder-statements en quiz-checker.
- `.github/workflows/pages.yml`: zet `app/` online via GitHub Pages bij elke push naar main. Repo: https://github.com/MrHarry123/gameduel. De Pages-bron is "GitHub Actions".

## Spelmodi (`mode` in de pakket-JSON)

- `classic` (tab "Hints"), bestand `pakket-N.json`: vraag, antwoord en precies 4 hints. Een goed antwoord levert 5 punten op, min 1 per gebruikte hint.
- `open-hints`, bestand `open-hints-N.json`: alleen vraag en antwoord. De vrager verzint zelf hints. De puntentelling is gelijk aan classic.
- `open`, bestand `open-N.json`: alleen vraag en antwoord. Goed is 1 punt, fout is 0.
- `statements`, bestand `stellingen-N.json`: 3 uitspraken per ronde, met de vraag "Welke uitspraak is waar?" of "Welke uitspraak is NIET waar?".

## Vaste regels

- **Service-worker-cache:** wijzig je een bestand dat in de `ASSETS`-lijst van `app/sw.js` staat, verhoog dan in dezelfde ronde, zonder te vragen, `CACHE_NAME` met 1 (bijv. `quiz-duel-v61` → `quiz-duel-v62`). Eén keer per ronde is genoeg. Een nieuw pakket betekent drie dingen: het JSON-bestand, een regel in `index.json` en een regel in de `ASSETS` van sw.js.
- **Vergrendelde pakketten:** pakketten met `"locked": true` mag je niet inhoudelijk wijzigen, omdat opgeslagen voortgang naar de positie van vragen in het pakket verwijst. Waarschuw eerst en vraag om bevestiging.
- **"Nieuw"-badge:** verschijnt bij pakketten die geen `locked` en geen `launched` hebben. Komen er nieuwe pakketten bij, zet dan `"launched": true` op alle bestaande niet-vergrendelde pakketten die die vlag nog niet hebben, maar niet op de nieuwe pakketten.
- **Dubbele vragen:** binnen één pakket mag geen vraag dubbel voorkomen. Tussen pakketten is dat niet streng: een nieuw pakket mag alleen niet overlappen met het vorige pakket van dezelfde modus.
- **Niveau van klassieke vragen:** caféquiz voor beginners. Hints moeten echt naar het antwoord leiden. Gebruik de Columbus-test: als de hint ook klopt bij een ander antwoord binnen hetzelfde onderwerp, is het een slechte hint.
- **Stijlreferentie** voor nieuwe pakketten: `tools/examples.csv` en `app/games/pakket-10.json` / `pakket-11.json`. Neem de toon over, niet de inhoud.

## Technische keuzes

- Geen backend. Alle voortgang staat in `localStorage` (key `quizDuelState`). Stel geen server of database voor tenzij daarom gevraagd wordt.
- Alle paden zijn relatief, zonder `/` vooraan, want de app draait onder een submap van GitHub Pages.
- **iOS PWA:** houd `viewport-fit=cover`, `black-translucent` status bar, `overscroll-behavior: none` en de vaste achtergrondlaag `body::before` aan. Gebruik `100dvh` en gebruik `env(safe-area-inset-*)` bewust: onderaan is de safe-area-padding met opzet weggehaald.
- Na een wijziging: adviseer de gebruiker de PWA op de iPhone helemaal te sluiten en opnieuw te openen, zodat de nieuwe cache geladen wordt.
- Lokaal testen: `cd app && python3 -m http.server 8765`.

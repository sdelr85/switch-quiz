# Switch Pakjesquiz — multiplayer webapp

Eén bestand: `index.html`. Geen server of account nodig: de host-browser is de spelserver, spelers verbinden via PeerJS (gratis publieke verbindingsdienst) vanaf hun telefoon.

## Online zetten (GitHub Pages)
1. Maak een nieuwe repository op GitHub, bv. `switch-quiz`.
2. Upload `index.html` in die repository.
3. Ga naar Settings → Pages → Branch: `main`, map `/ (root)` → Save.
4. Na een minuut staat de app op `https://<gebruikersnaam>.github.io/switch-quiz/`.

## Spelen
1. Host opent de pagina op tv/laptop, stelt aantal spelers, namen en volgorde in, kiest voorbeeldquiz of plakt AI-JSON, en start het spel.
2. Spelers scannen de QR-code (of surfen naar de link met spelcode) en kiezen hun naam.
3. Per ronde: anagram raden, dan 10 vragen. Wie eerst op zijn telefoon drukt, wordt groen en antwoordt hardop. Pas daarna klikt de beheerder op 'Toon antwoord' (zo lekt het antwoord niet op het tv-scherm vóór er geantwoord is) en tikt juist/fout; de rij schuift.
4. Laatste van de ronde valt af en opent een pakje. Laatste ronde is een duel, winnaar speelt de finale van plaats 5 naar 1.
5. Opnieuw spelen met bv. 5 spelers: herlaad de pagina, pas het aantal aan, kopieer de AI-prompt, plak de JSON en start opnieuw.

Let op: de host-pagina moet open blijven tijdens het spel, die houdt de spelstand bij.

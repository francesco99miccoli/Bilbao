# Bilbo · Abendua 2026

Itinerario web per il viaggio a Bilbao dal 26 al 29 dicembre 2026, in stile basco.

- **Egunak**: programma giorno per giorno, con la giornata in macchina (opzione costa o San Sebastián)
- **Jatetxeak**: pintxos, txuleta, tortillas e copas, con i pulsanti "provato" e "prenotato" e il link alla mappa
- **Erreserbak**: checklist di cosa prenotare
- **Argibideak** e **Hiztegia**: info pratiche e parole utili in euskera

C'è anche `indexSmartphone.html`, una versione per iPhone (12 e SE) con barra di navigazione in basso. Da Safari si può aggiungere alla schermata Home e si apre come un'app.

Ogni pagina è un unico file HTML, senza build. I segni di spunta restano salvati nel browser di ciascun dispositivo.

## Pubblicarlo con GitHub Pages

1. Carica `index.html` (e questo README) nella root del repo.
2. Vai in **Settings → Pages** e scegli **Deploy from a branch**, branch `main`, cartella `/ (root)`.
3. Dopo un minuto il sito è su `https://<utente>.github.io/Bilbao/`.

## Modificare l'itinerario

Tutti i contenuti sono negli array `DAYS`, `PLACES`, `TODO` e `GLOSS` all'inizio dello `<script>` in `index.html`.

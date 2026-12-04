# SOUL Paper – Handy-App

Paper-Trading-Ansicht für das Memecoin-Modul von SOUL. **Nur Spielgeld, modellierte Kurse, kein Echtgeld.**
Die App kann keine Wallet verbinden und keine Order senden.

## Aufs iPhone
1. Die Seite in **Safari** öffnen (Link unter „Settings → Pages“ dieses Repositorys).
2. Teilen-Knopf → **„Zum Home-Bildschirm“**.
3. Ab jetzt startet SOUL wie eine App, ohne Browserleiste, und läuft auch offline.

## Was drin ist
Konto mit Verlauf, Scanner, Positionen, Verlauf, Strategie-Einstellungen und Not-Stopp.
Kosten: 1,25 % Gebühr je Seite, mindestens 1 % Slippage, Prioritätsgebühr 0,0005 SOL.

## Strategie bleibt privat
Im Code stehen nur **Beispielwerte**. Eigene Werte trägt man unter „Regeln“ ein; sie werden nur im Speicher
des eigenen Geräts abgelegt (localStorage) und nie hochgeladen. Neues Handy oder Browserdaten gelöscht → neu eintragen.

Dateien: `index.html` (App), `manifest.webmanifest` + Symbole (Home-Bildschirm), `sw.js` (offline).

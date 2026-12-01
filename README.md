# Geheimer Adventskalender für Hayatimin Anlmai ❤️

Romantischer Adventskalender für Dezember 2026 mit Passwort-Eingang, animierten Türchen, persönlichen Nachrichten, Mini-Spielen und optionaler Klangfolge.

## Dateien
- `index.html` – Seitenstruktur und geheimer Eingangsbildschirm
- `style.css` – Rot-Gold-Design, Animationen und responsive Darstellung
- `script.js` – Passwort, Türchen, Nachrichten, Spiele, Datum und Fortschritt

## Lokal testen
`index.html` im Browser öffnen. Für die Google-Schriftarten ist Internet erforderlich. Das Passwort lautet `coconami`.

## Auf GitHub Pages veröffentlichen
1. Neues GitHub-Repository erstellen, z. B. `adventskalender-hayat`.
2. Die drei Dateien `index.html`, `style.css` und `script.js` direkt in das Repository hochladen.
3. **Settings → Pages** öffnen.
4. Unter **Build and deployment** `Deploy from a branch` auswählen.
5. Branch `main` und Ordner `/ (root)` wählen, speichern.
6. Nach dem Deployment die von GitHub angezeigte Pages-Adresse öffnen.

## Personalisierte Inhalte
Die Texte befinden sich im Array `surprises` am Anfang von `script.js`. Du kannst `title` und `content` bearbeiten. Zeilenumbrüche schreibst du als `\n`. Die Insider zu Coco & Nami, Valorant und dem 28.12. sind bereits eingebaut.

## Datum und Türchen
Der Kalender ist für den 1.–24. Dezember 2026 eingestellt. Türchen werden nach lokalem Browserdatum freigeschaltet; frühere Türchen bleiben erneut öffnbar. Der Öffnungsfortschritt liegt lokal im Browser (`localStorage`).

## Wichtiger Hinweis zum Passwort
Das Passwort `coconami` ist eine dekorative Zugangshürde. Da GitHub Pages eine statische Website hostet, steht das Passwort im JavaScript-Quelltext und kann von technisch versierten Besuchern gefunden werden. Es ist kein echter Schutz für vertrauliche Inhalte. Für echten Schutz wäre ein Backend mit serverseitiger Anmeldung nötig.

## Musik
Die optionale Melodie wird synthetisch im Browser erzeugt und startet erst nach Klick.

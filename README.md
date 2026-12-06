# JIE-Weihnachtsfest-26-Rallye

Die Punsch-Rallye: Web-App für die Weihnachts-Schnitzeljagd der JIE-Laufgruppe in Jena.

- `index.html` ist die ganze App. Sie läuft über GitHub Pages (Branch `gh-pages`).
- Spielstände, Fotos und Countdown liegen in Firebase (Firestore).
- Fragen, Rätsel und Lösungen liegen verschlüsselt in `content.enc.json`. Den Schlüssel trägt die Orga einmal in der Orga-Zentrale ein, er liegt dann geschützt in Firebase.
- Bilder für die Bilderrätsel kommen in den Ordner `img/`.

Orga-Zentrale: Adresse der Seite mit `#orga` am Ende.
Demo ohne Firebase (Daten nur im eigenen Browser): Adresse mit `?demo` am Ende.

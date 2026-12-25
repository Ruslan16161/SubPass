[English](../README.md) | [Русский](README.ru.md) | [Español](README.es.md) | [中文](README.zh.md) | **Deutsch**

# SubPass

**Abo- und Guthabenreichweiten-Tracker im Apple-Wallet-Stil – 100 % lokal, ohne Backend**

> Wisse, für wie viele Abbuchungen dein Guthaben reicht und wann du aufladen musst.

![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4.16-06B6D4?logo=tailwindcss&logoColor=white)
![htm](https://img.shields.io/badge/htm-3.1.1-673AB8)
![Lucide](https://img.shields.io/badge/Lucide-0.469.0-F56565)
![Build](https://img.shields.io/badge/build-none-brightgreen)
![Data](https://img.shields.io/badge/data-100%25_local-blue)

Eine Web-App auf einer einzigen Seite für alle, die Abos von einem Prepaid-Guthaben wie dem der Apple ID bezahlen. Ohne Server, ohne Konto, ohne Build-Schritt.

## Funktionen

- **Apple-ID-Guthaben im Blick.** Sieh, wie lange das Geld reicht, welche Abbuchung zuerst scheitert und wie viel fehlt.
- **Mehrere Guthaben.** Apple ID, Google Play, Bankkarte, PayPal, Bargeld und mehr, jeweils mit eigener Prognose. Beim Löschen eines Guthabens wandern seine Abos auf ein anderes (möglichst in gleicher Währung), und das lässt sich rückgängig machen; das einzige Guthaben lässt sich nicht löschen. Unter der geöffneten Karte gibt es die Tasten „Aufladen & bearbeiten“ und „Guthaben löschen“. Standardnamen (Bargeld, Bankkarte usw.) folgen der Sprache der Oberfläche; selbst eingegebene Namen bleiben unverändert.
- **„Was wäre, wenn“-Schieberegler.** Probiere einen Aufladebetrag aus, bevor du bezahlst.
- **Abos.** Abrechnung alle 30 Tage, alle 365 Tage oder mit Testphase; „Abgebucht“ und „Überspringen“ lassen sich rückgängig machen.
- **Analyse.** Ausgaben pro Monat und Jahr und der Betrag für die nächsten 30 Tage.
- **Kalendererinnerungen.** Abos auswählen und als `.ics` für den Apple- oder Google-Kalender exportieren.
- **Beliebte Dienste.** Vorlagen wie SoundCloud Go+, Apple TV+, Xbox Game Pass, PlayStation Plus, Discord Nitro und Microsoft 365 tragen einen ungefähren US-Preis und den Abrechnungszyklus ein.
- **Symbol auf dem Home-Bildschirm.** Die Seite zum Home-Bildschirm von iOS oder Android hinzufügen und wie eine App öffnen. Ein erneutes Tippen auf den Tab „Guthaben“ führt zurück zum Kartenstapel.
- **Drei Währungen.** €, $ und ₽ mit selbst festgelegten Wechselkursen; umgerechnete Beträge sind mit „≈“ markiert.
- **Fünf Sprachen.** Englisch, Russisch, Spanisch, vereinfachtes Chinesisch und Deutsch, anhand des Browsers erkannt.
- **Helles und dunkles Design**, zuerst fürs Smartphone gestaltet, ab 320 px.

## Datenschutz

- Deine Daten liegen ausschließlich im `localStorage` deines Browsers. Es gibt keinen Server und keine Analyse-Tools.
- Eine Content Security Policy (`connect-src 'none'`) verhindert, dass die Seite Netzwerkanfragen mit deinen Daten stellt.
- Internet ist nur nötig, um die Bibliotheken von einem CDN zu laden (unpkg.com und cdn.tailwindcss.com).
- Die App verbindet sich weder mit Apple noch mit Zahlungsdiensten: Guthabenstände trägst du selbst ein.
- Beim Löschen der Websitedaten geht alles verloren. Exportiere deshalb ab und zu eine JSON-Sicherung in den Einstellungen.

## Erste Schritte

Lade das Repository herunter oder klone es und öffne `index.html` in einem modernen Browser. Mehr ist nicht nötig.

Alternativ mit lokalem Server:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Öffne dann <http://localhost:8000>.

Zum Ausprobieren tippe auf dem leeren Guthaben-Bildschirm auf **Demodaten laden**.

## Projektaufbau

| | |
|---|---|
| `index.html` | die gesamte App |
| `CLAUDE.md` | Regeln für die Arbeit am Code (auf Russisch) |
| `docs/` | übersetzte Dokumentation |

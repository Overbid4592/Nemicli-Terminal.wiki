# ❓ Hilfe

Hier findest du schnelle Antworten. Du kannst auch einfach die KI in NemiCLI fragen, sie kennt die Befehle.

## Installation

**Windows warnt beim Start des Setups. Ist das schlimm?**
Das Zertifikat ist selbst erstellt, deshalb kennt Windows es nicht. Lade das Setup nur von den [Releases](https://github.com/Overbid4592/Nemicli-Terminal/releases/latest) und prüfe es in PowerShell:

```powershell
Get-FileHash .\PublicNemiCLI-Setup-<Version>.exe -Algorithm SHA256
```

Statt `<Version>` trägst du die Nummer ein, zum Beispiel `11.42`. Der Wert muss zu dem im Release passen. Groß- und Kleinschreibung ist dabei egal. Passt er nicht, starte die Datei bitte nicht.

**Wie aktualisiere ich?**
Lade das neue Setup und starte es. Deine Daten bleiben erhalten.

## Bedienung

**Ein Befehl lässt sich nicht tippen.**
Öffne `/control` und such ihn dort. Mit ⭐ machst du ihn zum Favoriten, danach geht er auch direkt.

**Wie halte ich die KI an?**
Mit `Esc`. Das wirkt sofort und löscht nichts. Mit „weiter“ geht es weiter.

**Ich habe etwas gelöscht. Ist es weg?**
Hat NemiCLI es gelöscht, hol es mit `/undo` aus seinem Papierkorb zurück. Dort bleibt es 30 Tage.

## Modelle

**Brauche ich eine starke Grafikkarte?**
Für Cloud-Modelle nicht. Lokale Modelle und Bilder laufen mit einer NVIDIA-Grafikkarte deutlich schneller.

**Das Malen startet nicht.**
Öffne `/bild modell` und klick auf „Ordner prüfen“. Dort steht, welche Datei fehlt.

**Mein lokales Modell ist sehr langsam.**
Vielleicht rechnet es ohne Grafikkarte. `/einrichten` zeigt, ob PyTorch zu deiner Karte passt.

## Datenschutz

**Wohin gehen meine Gespräche?**
Mit einem lokalen Modell bleiben sie auf deinem Rechner. Mit einem Cloud-Modell gehen sie an den Anbieter, den du gewählt hast. NemiCLI sendet keine Telemetrie. Mehr dazu: [Datenschutz und Sicherheit](https://github.com/Overbid4592/Nemicli-Terminal/blob/main/docs/Datenschutz-und-Sicherheit.md)

**Wo liegen meine API-Schlüssel?**
Verschlüsselt auf deinem Rechner.

## 🩺 Es hakt immer noch?

1. `/system selbsttest` prüft deine Installation.
2. Schau nach, ob es schon eine [neuere Version](https://github.com/Overbid4592/Nemicli-Terminal/releases/latest) gibt.
3. Beschreib das Problem in einem [Issue](https://github.com/Overbid4592/Nemicli-Terminal/issues). Hilfreich sind die Version und was du gerade gemacht hast.

> 🔐 Bitte schreib **keine Passwörter, Schlüssel oder privaten Daten** in ein Issue. Sicherheitslücken meldest du vertraulich, so wie es in [SECURITY.md](https://github.com/Overbid4592/Nemicli-Terminal/blob/main/SECURITY.md) steht.

# 🚀 Erste Schritte

In ein paar Minuten kann es losgehen. Du brauchst **Windows 11**. Adminrechte brauchst du nicht.

## 1. Installieren

1. Lade `PublicNemiCLI-Setup-<Version>.exe` von den [Releases](https://github.com/Overbid4592/Nemicli-Terminal/releases/latest).
2. Starte die Datei.
3. Wähle beim ersten Start einen Ordner für deine Daten.

> 💡 Windows kann beim Start nachfragen, weil das Zertifikat selbst erstellt ist. Wie du die Datei vorher prüfst, steht unter [[Hilfe]].

## 2. Einrichten

Tippe in NemiCLI:

```
/einrichten
```

NemiCLI zeigt dir Schritt für Schritt, was noch fehlt. Modelle zum Malen, Sprechen oder Musikmachen sind freiwillig.

## 3. Eine KI auswählen

```
/model
```

| Weg | Gut für dich, wenn … |
|---|---|
| ☁️ **Cloud** | du sofort loslegen willst. Du brauchst einen API-Schlüssel des Anbieters. |
| 💻 **Lokal** | alles auf deinem Rechner bleiben soll. Eine NVIDIA-Grafikkarte macht es viel schneller. |
| 🔌 **Ollama, LM Studio und andere** | du so ein Programm schon nutzt. Läuft es, erscheint es von selbst. |

## 4. Losreden

Schreib einfach, was du möchtest. Zum Beispiel:

- „Was liegt in diesem Ordner?“
- „Erinnere mich in 20 Minuten an den Tee.“
- „Mal mir einen Fuchs im Schnee.“

## 🎛️ Alle Befehle finden

Am Anfang kannst du im Terminal nur `/control` und wenige wichtige Befehle direkt tippen. Das hält es übersichtlich.

**`/control` öffnet das Controlcenter.** Dort findest du alles. Markierst du einen Befehl mit ⭐ als Favorit, kannst du ihn danach auch direkt tippen.

Die Befehle in diesem Wiki, zum Beispiel `/kugel` oder `/bild`, findest du genauso dort.

## ⌨️ Die wichtigsten Tasten

| Taste | Was passiert |
|---|---|
| `Esc` | hält sofort alles an, gelöscht wird dabei nichts |
| `F8` | gibt eine angezeigte Änderung frei |
| `Shift` + `Tab` | wechselt den Arbeitsmodus |
| `Strg` + `K` | sucht in Befehlen und Einstellungen |
| `F12` | sichert das Gespräch |

## 🚦 Wie viel darf die KI allein?

| Modus | Verhalten |
|---|---|
| 💬 `chat` | fragt bei jeder Aktion |
| 👁️ `lesen` | darf nur lesen |
| ⚙️ `normal` | liest sofort, fragt vor dem Ändern |
| ⚡ `auto` | arbeitet fünf Minuten im aktuellen Ordner allein, Riskantes fragt weiter |
| 🚀 `autoan` | wie `auto`, bleibt aber an, bis du umschaltest |

**Weiter geht es mit:** [[Die Kugel]] · [[Bilder malen]] · [[Persönlichkeiten]]

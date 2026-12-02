<p align="center"><img src="kohlmeise.png" width="140" alt="Pikku – Kohlmeise"></p>

<h1 align="center">Pikku</h1>
<p align="center"><b>Euer Nest, Eure Familie, Eure Freunde – der kleine Messenger, der Euch gehört.</b><br>
Alles verbunden. Alles zu Hause.</p>

---

Pikku ist ein Familien-Messenger und Familienplaner: Chat, Kalender, Listen, Putzplan, Routinen für Kinder und Spiele.
Jede Familie hat ihr **eigenes kleines Nest** – einen Raspberry Pi im Holz-Vogelhaus oder den PC zu Hause.
Es gibt keinen zentralen Server, keine Telefonnummer, keine E-Mail-Adresse, keine Werbung und kein Abo.
Das Nest ist nur über **Tor** erreichbar, alle Nachrichten sind **Ende-zu-Ende-verschlüsselt**.

Hier liegen die **fertigen Dateien** zum Herunterladen – unter **[Releases](../../releases)**.

## Welche Datei brauche ich?

| Für … | Datei | So geht's |
|---|---|---|
| 🏠 **Das Vogelhaus** (Raspberry Pi 4/5) | `pikku-nest-os-<Version>-arm64.img.xz` | Mit dem [Raspberry Pi Imager](https://www.raspberrypi.com/software/) unter „Eigenes Image“ auf eine Speicherkarte schreiben. **Nicht entpacken.** Danach im Heimnetz `http://pikku-nest.local:8080` öffnen. |
| 🤖 **Android-Handy** | `Pikku-<Version>.apk` | Aufs Handy laden und öffnen; Android fragt einmal, ob Apps aus dieser Quelle erlaubt sind. Tor ist eingebaut. |
| 🍏 **iPhone** (Übergang) | – | Noch keine eigene App. Bis dahin: kostenlose App **Orbot** + **Safari**. Die Web-Version liefert euer Nest selbst aus – herunterladen musst du nichts. `Pikku-<Version>-Web.zip` liegt nur zur Vollständigkeit hier. |

**Prüfsummen:** Zu jeder Datei gibt es eine `.sha256`- bzw. `SHA256SUMS`-Datei. Unter Windows prüfen:
`Get-FileHash <Datei> -Algorithm SHA256` – die Zahl muss genau übereinstimmen.

## Ehrlich gesagt

- Pikku ist **noch in Entwicklung** und wird gerade zum ersten Mal auf echter Hardware ausprobiert. Alle Dateien sind als *Pre-release* markiert.
- Die Dateien sind **noch nicht mit einer digitalen Unterschrift versehen** (Code-Signing). Windows oder Android warnen deshalb beim Öffnen.
- Eine **unabhängige Sicherheitsprüfung** gab es noch nicht.
- Der **Quellcode** wird unter der Lizenz **AGPL-3.0-or-later** veröffentlicht, sobald er so weit ist. Name und Logo „Pikku“ sind davon ausgenommen.

## Sicherheitslücke gefunden?

Bitte nicht öffentlich als Issue melden, sondern über **Security → „Report a vulnerability“** in diesem Repository. Danke! 🐦

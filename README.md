# FancyTags

Pixel-Art-Rangabzeichen als echte Minecraft-Spielerköpfe – **ohne Ressourcenpaket**.
Jeder Rang ist ein durchgehendes 8-Pixel-Badge in seiner LuckPerms-Farbe, das der Client
wie einen normalen Vanilla-Kopf vom Mojang-Texturserver lädt.

![Vorschau aller Ränge](artwork/Rang-Vorschau.png)

| | |
|---|---|
| **Server** | Paper **26.2** und **26.3** |
| **Java** | **25** |
| **Optional** | LuckPerms, TAB, PlaceholderAPI, MiniPlaceholders |
| **Spieler-Client** | nichts – kein Pack, keine Mods |
| **Version** | `2.0.0` |

## Auf einen Blick

- **Kein Ressourcenpaket, keine Downloads beim Spieler.** Die Badges sind signierte
  Mojang-Kopfprofile und liegen fertig in der JAR.
- **Kein MineSkin-Schlüssel im Betrieb.** Signiert wird einmalig beim Bauen, nie auf dem Server.
- **23 neu gezeichnete Ränge** auf Basis der Original-OWNER-Geometrie, jeder in der Farbe
  des aktuellen LuckPerms-Exports; OWNER behält sein unverändertes Original-Artwork.
- **Pro Server umschaltbar:** pro Rang entweder Grafik oder der exakte LuckPerms-Text.
- **Bestehende `tags.yml` bleibt gültig:** alte `fancytags:ranks/...`-Sprites zeigen automatisch
  die passenden Köpfe, eigene Sprites aus anderen Packs bleiben unberührt.
- **Geprüft:** Unit-Tests, Golden-Check der Grafik und echte Paper-Server in beiden Versionen.

## Schnellstart

1. `FancyTags-2.0.0.jar` nach `plugins/` kopieren und den Server starten.
2. Es entstehen `plugins/FancyTags/tags.yml` und `plugins/FancyTags/display-switch.yml`.
3. Prüfen: `/tags test` zeigt alle Ränge als Grafik, `/tags list` listet sie auf.
4. In TAB den Platzhalter verwenden, z. B. `%tags_owner%`, `%tags_admin%`, `%tags_team%`.

Kein Eintrag in `server.properties`, kein `resource-pack`, kein Schlüssel, kein Neustart-Zwang
beim Spieler.

## Die Ränge

`owner`, `co-owner`, `team-leitung`, `dev-leitung`, `admin`, `dev`, `co-admin`, `mod-plus`,
`mod`, `sup-plus`, `partner`, `sup`, `builder`, `media`, `netherite`, `amethyst`, `og-rang`,
`diamond`, `gold`, `eisen`, `stone`, `leather`, `spieler`, `team`

Grundlage ist der aktuelle LuckPerms-Export: 23 Rangpräfixe ohne Trenner plus das reine
`[TEAM]`-Suffix. Clan-Tags und Kombinationen sind bewusst nicht enthalten.
Aus jedem Schlüssel wird ein Platzhalter `%tags_<schlüssel>%`.

> Die Grafik ist eine **Build-Vorlage**, kein Client-Download: `artwork/FancyTags-Ranks.zip`
> enthält die verlustfreien 8×8-Kacheln, `artwork/Rang-Vorschau.png` die Übersicht.

## Platzhalter

| System | Syntax | Rückgabe |
|---|---|---|
| PlaceholderAPI | `%tags_admin%` | MiniMessage (Grafik) bzw. `&`-Codes (Textregel) |
| MiniPlaceholders | `<fancytags:tag:admin>` | MiniMessage |
| MiniPlaceholders (intern) | `<fancytags:internal:admin>` | wie oben, ignoriert `display-switch.yml` |

FancyTags liest **nichts** aus LuckPerms und schreibt nichts dorthin. Die Rangtexte sind
normale Einträge in `tags.yml`; LuckPerms entscheidet nur, wer welchen Platzhalter angezeigt
bekommt.

## Kommandos

Alias: `/fancytags`

| Kommando | Wirkung |
|---|---|
| `/tags list` | Übersicht aller Ränge |
| `/tags test` | jeden Rang direkt als Grafik ausgeben |
| `/tags view <rang>` | Details zu einem Rang |
| `/tags reload` | `tags.yml` und `display-switch.yml` neu laden |
| `/tags rename <alt> <neu>` | umbenennen (mit Bestätigungsbutton) |
| `/tags delete <rang>` | löschen (mit Bestätigungsbutton) |
| `/tags generate <name> url <bild-url>` | eigenes Bild-Badge erzeugen¹ |
| `/tags generate <name> file <datei>` | dasselbe aus `plugins/FancyTags/import/`¹ |

¹ braucht einen MineSkin-Schlüssel in `plugins/FancyTags/config.yml` (`mineSkin.apiKey`).
Ohne Schlüssel ist die Funktion deaktiviert; die 24 mitgelieferten Ränge brauchen sie nie.

## Grafik oder Originaltext

In `plugins/FancyTags/display-switch.yml` steht jede Regel auskommentiert. Entferne **nur das
erste `#`** der gewünschten Zeile – Einrückung, Anführungszeichen, Farbcodes und Leerzeichen
nicht verändern:

```yaml
tags:
  owner: {anzeige: text, text: "&c&lᴏᴡɴᴇʀ &r&7| &c"}
```

Danach `/tags reload` und z. B. `/papi parse me %tags_owner%` testen.
Zeile wieder auskommentieren ⇒ zurück zur Grafik.

Die Datei ist absichtlich getrennt von `tags.yml`: so bleiben eigene Tags und die
mitgelieferten Regeln unabhängig pflegbar.

## Bestehende Installation übernehmen

1. Server stoppen und `tags.yml` sowie `display-switch.yml` sichern.
2. Beide Dateien umbenennen, Server starten – die neuen Standards werden erzeugt.
3. Eigene Tags und Regeln aus der Sicherung ergänzen.

Eigene Daten werden nie stillschweigend überschrieben. Wer nichts umbenennt, behält alles;
alte Pack-Sprites in `tags.yml` zeigen trotzdem die neuen Köpfe.

## TAB, PlaceholderAPI und Farben

- TAB muss `%tags_<rang>%` auf dem **Backend** über PlaceholderAPI auswerten.
- Grafiken kommen als MiniMessage: die Anzeige muss MiniMessage rendern können.
- Textregeln liefern `&`-Codes: die Anzeige muss Legacy-Farben unterstützen.
- Verschachtelte Platzhalter (das Ergebnis enthält erneut `%...%`) muss die Anzeige selbst
  rekursiv auflösen – FancyTags tut das nicht.
- Erster Test immer `%tags_admin%` direkt in TAB, ohne Verschachtelung.

## Selbst bauen

```sh
./gradlew :paper:shadowJar                      # -> paper/build/libs/FancyTags-2.0.0.jar
./gradlew :plugin:test                          # Unit-Tests
./gradlew :paper:runServer -PpaperVersion=26.2  # Testserver in paper/run/26.2
./gradlew :paper:runServer -PpaperVersion=26.3
```

Für den Bau müssen die signierten Kopfprofile vorhanden sein
(`plugin/src/main/resources/head-textures.properties` und `rank-heads.properties`).
Fehlen sie, bricht der Build mit einer klaren Meldung ab, statt eine unbrauchbare JAR zu liefern.

## Continuous Integration

| Workflow | Inhalt |
|---|---|
| **Paper compatibility** | Tests, Build gegen 26.2 **und** 26.3, Inhaltsprüfung der JAR; veröffentlicht wird erst, wenn beide grün sind |
| **smoke** | startet echte Paper-Server 26.2 und 26.3 und prüft `Enabling FancyTags` sowie Fehlerfreiheit |
| **Inspect original badge artwork** | Golden-Check: 23 Ränge, 133 Kacheln, 122 eindeutige Gesichter, Kachelzahl = Strip-Breite |

Die JAR wird als Artefakt `FancyTags-Paper-26.2-26.3` veröffentlicht; jeder Lauf nennt die
SHA-256-Prüfsumme im Build-Log. Die signierten Kopfprofile werden nach erfolgreichem Bau
automatisch zurück in den Branch committet, damit Folgebuilds offline funktionieren.

## Werkzeuge und Kunstwerk

| Pfad | Zweck |
|---|---|
| `artwork/FancyTags-Ranks.zip` | verlustfreie 8×8-PNG-Vorlage je Kachel (Build-Input, kein Client-Download) |
| `artwork/Rang-Vorschau.png` | Übersichtsbild aller Ränge |
| `tools/badges/build.py` | zeichnet die 23 Ränge aus der OWNER-Geometrie und prüft sie gegen den Golden-Stand |
| `tools/badges/reference.py` | liest die Original-Strips als Stilreferenz aus |
| `tools/badges/sign_heads.py` | signiert jede Kachel einmalig und vergleicht die Pixel der Mojang-Textur |

## Fehlersuche

| Symptom | Ursache / Lösung |
|---|---|
| Köpfe wirken wie Steve/Alex | Textur noch nicht geladen – neu einloggen oder Client neu starten |
| Badge fehlt in TAB | Platzhalter wird nicht ausgewertet; `%tags_admin%` direkt testen |
| Text statt Grafik | Regel in `display-switch.yml` ist aktiv – wieder auskommentieren, `/tags reload` |
| `&c` o. Ä. sichtbar | Anzeige rendert kein MiniMessage bzw. keine Legacy-Farben |
| Eigene Badges fehlen | `tags.yml` aus der Sicherung ergänzen |
| Build bricht mit „Signed rank heads are missing“ ab | `head-textures.properties`/`rank-heads.properties` fehlen im Checkout |
| `%tags_clan%` unbekannt | Clan-Tags sind absichtlich nicht Teil der Standards |

## Bekannte Grenzen

- Die Darstellung ist serverseitig geprüft (Paper 26.2/26.3, Unit-Tests), nicht automatisiert
  im Client oder in TAB.
- Es gibt derzeit keine eigenen Permission-Nodes; schütze `/tags` bei Bedarf über deine
  Server-Rechte oder einen Command-Blocker.
- Das Plugin synchronisiert keine Ränge zwischen Servern – es zeigt nur, was in `tags.yml` steht.

## Herkunft und Lizenz

Abgeleitet von [Vatten/baserad](https://github.com/Vatten/baserad). Autor: `SampleCraft`.
Lizenz: Apache 2.0, siehe [`LICENSE`](LICENSE).

Upstream-Änderungen übernehmen:

```sh
git remote add baserad https://github.com/Vatten/baserad
git remote update
git cherry-pick <sha-of-commit>
git remote remove baserad
```

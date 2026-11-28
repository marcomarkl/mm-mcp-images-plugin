# mm-mcp-images

Plugin **mm-mcp-images** mit Konnektor und Skill, beide unter demselben Namen. Das Repo ist öffentlich,
den Konnektor nutzen können aber nur freigeschaltete Personen (Anmeldung mit Mailadresse und Code).
Gebaut aus dem Repo `mcp-image` (`scripts/plugin-release.sh`), hier nichts von Hand ändern.

## Was der Konnektor kann

Claude erzeugt und bearbeitet Bilder mit OpenAI GPT Image, mit Ihrem eigenen OpenAI-API-Key und auf
Rechnung Ihres OpenAI-Kontos. Den Key tragen Sie selbst auf der Kontoseite ein; er liegt verschlüsselt
auf dem Server und geht nie an Claude.

**Erzeugen und bearbeiten**

- Bilder aus einer Beschreibung, bis zu 10 auf einmal, in Größen bis 3840x2160, Qualität von „low“ bis „max“
- Modelle GPT Image 2.6 (Sunburst für Qualität, Flare für Tempo) und 2.5
- Formate PNG, JPEG, WebP, transparente Hintergründe, animierte GIFs, Vektorgrafik als SVG
- Bearbeiten und Kombinieren von bis zu 16 Bildern, mit Maske oder Markierungen
- Lange Aufträge laufen weiter, auch wenn Claude zwischendurch die Antwort abgibt; Claude holt das Ergebnis ab

**Eigene Bilder und Ablage**

- eigene Fotos über einen Hochlade-Link (Handy oder Rechner) oder von einer https-Adresse, die Sie nennen;
  Ort und Aufnahmegerät werden entfernt
- jedes Bild mit Download-Link; Bilder bleiben 24 Stunden auf dem Server und werden dann gelöscht

**Kosten**

- Kosten je Bild in Dollar und Euro (Referenzkurs der EZB), Verbrauch im Monat
- ein Monatsbudget in Euro, ab dem der Server keine neuen Aufträge annimmt, oder bewusst kein Budget
- höchstens 30 Aufträge je Stunde

**Der Skill** zeigt Claude, wie Bilder für typische Zwecke gelingen: Social-Media-Formate, Produktfotos
und Freisteller, Logos und Icons, Infografiken und Folien, Text im Bild, Retusche, Stiltransfer,
gleichbleibende Figuren, GIFs.

**Nicht möglich**

- Bilder, die Sie in den Chat ziehen, direkt weitergeben (Claude gibt Ihnen dafür einen Hochlade-Link)
- Bilder länger als 24 Stunden aufbewahren, eine Galerie
- Key, Budget und Moderationsstufe über Claude ändern (nur auf der Kontoseite)
- Teilbilder während der Erzeugung, Batch-Aufträge

Was Claude erzeugt oder abruft, steht danach in Ihrer Unterhaltung mit Claude. Prompts und Bilder gehen
zur Bearbeitung an OpenAI.

## claude.ai und Claude Desktop

1. Einstellungen → Customize → Plugins → Add → Add marketplace, `marcomarkl/mm-mcp-images-plugin` eintragen.
2. Beim Marketplace „Sync automatically“ einschalten, dann hält sich das Plugin selbst aktuell.
3. Plugin „mm-mcp-images“ installieren, im Reiter „Connectors“ des Plugins verbinden und
   mit Mailadresse und Code anmelden.
4. Auf der Kontoseite den OpenAI-Key eintragen und ein Budget wählen. Bei OpenAI zusätzlich ein
   Ausgabenlimit für den Key setzen.

## Claude Code

```bash
claude plugin marketplace add marcomarkl/mm-mcp-images-plugin
claude plugin install mm-mcp-images@mm-mcp-images
```

Automatische Updates unter `/plugin` → Marketplaces → mm-mcp-images einschalten. Den Konnektor
unter `/mcp` anmelden.

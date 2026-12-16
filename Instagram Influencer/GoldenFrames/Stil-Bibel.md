# Stil-Bibel: Spark to Gold

> Diese Regeln gelten für **jedes** Video, jedes Bild und jedes Produkt. Wenn etwas nicht passt: hier nachschauen.
> Name: **Spark to Gold** · Handle: **@sparktogold** · Web: **sparktogold.com** · Claim: **One idea. One frame. Every day.**
> Marken-Satz (Shirts, Workbook, Bio): **Every gold starts with a spark.** · Variante: *Spark today. Gold tomorrow.*
> Bedeutung: „Vom Funken zum Gold“: Ein kleiner Anfang wird zu etwas Wertvollem. Kein negatives Wort, nur Aufbruch.

---

## 1. Der Look auf einen Blick

| Element | Regel |
|---|---|
| **Hintergrund** | Tiefschwarz (#0A0A0A), glänzender schwarzer Boden mit leichter Spiegelung |
| **Figuren** | Weiße, matte **Knet- bzw. 3D-Figuren ohne Gesicht**: runder Kopf, schlichter Körper, keine Kleidung, keine Haare |
| **Akzentfarbe** | **Nur Gold (#D4AF37)**, metallisch mit leichtem warmem Leuchten. **Genau ein** goldenes Element pro Szene: die „Erkenntnis“ (Schlüssel, Faden, Tür, Licht, Ziegel …) |
| **Alles andere** | Weiß, hellgrau oder schwarz. **Kein Rot**, keine anderen Farben. |
| **Licht** | Ein weicher Spot von oben, viel Dunkelheit drumherum |
| **Komposition** | Mittig, viel leerer Raum, **eine Idee pro Bild** |
| **Format** | 9:16 (1080×1920) |
| **Länge** | 8–12 Sek., ruhige, langsame Bewegung, möglichst ein sauberer Loop |
| **Kamera** | Statisch oder ganz langsamer Zoom nach vorne. Keine Schnitte. |

## 2. Unsere Handschrift (das, was nur wir haben)

| Signatur | Wie | Wo |
|---|---|---|
| **Der goldene Rahmen** | In der letzten Sekunde zeichnet sich ein **dünner goldener Rahmen** um die Szene | Wird beim Schnitt eingefügt und kostet keine Credits |
| **Gold = die Erkenntnis** | Das Gold-Element ist immer die Lösung oder die Wahrheit der Idee | Im Startbild |
| **Eine Hauptfigur** | Immer die gleiche weiße Figur, damit man sie wiedererkennt | Charakter-Referenzbild an jeden Prompt anhängen |

## 3. Text im Video

| Regel | Wert |
|---|---|
| Schrift | **Space Mono** oder **IBM Plex Mono** (gratis, Google Fonts), GROSSBUCHSTABEN, weiter Buchstabenabstand |
| Farbe | Weiß. Höchstens **ein** Schlüsselwort in Gold. |
| Menge | Maximal 2 kurze Labels (z. B. „PERFECTIONIST“ / „ACTION TAKER“) **oder** ein Satz oben im ersten Drittel |
| Wasserzeichen | **@sparktogold** klein, unten mittig, ca. 40 % Deckkraft |
| Nie | Lange Sätze im Bild, Emojis, mehrere Schriften |

## 4. Ton

| Plattform | Musik |
|---|---|
| Instagram | Trend-Musik aus der **Instagram-Bibliothek**, ruhig, melancholisch oder cinematisch (wird in der App hinzugefügt) |
| TikTok / YouTube | Lizenzfrei (direkt im Video) oder Sounds aus der jeweiligen App |
| Nie | Stimme, Voiceover, Musik in CapCut unter Instagram-Reels legen |

## 5. Caption (Englisch)

```
[Zeile 1: die Idee in einem Satz – der Hook]

[2–3 kurze Zeilen Erklärung, ruhig, ohne Belehrung]

[Abwechselnd:]
Send this to someone who needs it.
– oder (ab Woche 2) –
Free wallpapers in bio.

#mindset #discipline #selfgrowth #psychology #sparktogold
```

## 6. Do & Don't

| ✅ Do | ❌ Don't |
|---|---|
| Konzept von viralen Ideen übernehmen, **Szene neu erfinden** | Szenen oder Texte von neuronvisuals 1:1 nachbauen |
| Eine Idee, ein Gold-Element | Mehrere Akzentfarben, volle Szenen |
| Universelle Themen: Disziplin, Masse vs. selbst denken, Beziehungen, Geduld | Politik, Religion, Heilversprechen, Finanztipps |
| Figuren klar künstlich (stilisiert) | Realistische Menschen (dann wäre ein KI-Label Pflicht) |
| Ruhige, langsame Bewegung | Hektische Kamera, Schnitte, Effekte |

## 7. Prompt-Bausteine

**Diesen Stil-Baustein an jeden Bild-Prompt hängen** (Nano Banana 2):

```
Minimalist 3D render, pure black background with a glossy black floor and subtle reflections.
Faceless white matte clay figures with smooth rounded heads and simple bodies, no facial features, no clothing.
Exactly one accent object in metallic gold (#D4AF37) with a soft warm glow; everything else white or light grey.
Soft single overhead spotlight, deep shadows, generous negative space, centered composition.
Vertical 9:16, calm, cinematic, high detail. No text, no logos, no red.
```

**Animations-Prompt-Gerüst** (Kling 3.0, Startbild anhängen):

```
Static camera [or: very slow push-in]. [EINE Handlung in einem Satz].
Slow, deliberate, smooth motion. The gold [Objekt] [was es tut].
Keep style, lighting, colors and background exactly as in the image.
No new objects, no text, no cuts. 10 seconds.
```

**Erst einmal:** ein **Charakter-Referenzblatt** der Hauptfigur generieren (vorne, seitlich, hinten, sitzend, gehend). Speichern als `Startbilder/000_figur_referenz.png` und an jeden Bild-Prompt anhängen.

## 8. Dateinamen

| Was | Ordner | Name |
|---|---|---|
| Startbild | `Startbilder/` | `001_perfektionist.png` |
| Rohe Clips | `Clips/001_perfektionist/` | `v1.mp4`, `v2.mp4` |
| Fertiges Reel | `Fertig/` | `001_perfektionist_final.mp4` |

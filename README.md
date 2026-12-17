# Lernzettel Vulkane & Gletscher (Geo LK, Reliefsphäre)

Interaktiver Lernzettel als Webseite:

- **26 Themen in 7 Kapiteln**: Handwerkszeug (Operatoren, Profil) · Erdinneres & Magma · Vulkanformen & Förderprodukte · Hot Spots & Fallbeispiele (Hawaii, Osterinsel, Ship Rock) · Gletscher & Glaziallandschaften (Haushalt, Bewegung, Trogtal, glaziale Serie) · Eiszeitalter & Klima (Pleistozän, Milanković, Albedo) · Südwestdeutschland (Zeittafel, Oberrheingraben, Schichtstufenland)
- **3 Erklärstufen** pro Thema: Einfach · Normal · Genauer
- **Erklärvideos** (YouTube) zu jedem Thema
- **Abhaken & Punkte**: Haken bei verstandenen Themen, Schnelltests, Ränge von „Schneeflocke“ bis „Eisschild“, Fortschritt als Bohrkern
- **2 Übungsklausuren** im Stil der Abi-Übungsaufgaben (40 VP, 90 Minuten) mit Timer, Erwartungshorizont und Notenpunkte-Rechner

Der Fortschritt wird nur im eigenen Browser gespeichert (localStorage).

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | Lernzettel |
| `uebungsklausur-1.html` | Übungsklausur 1: Kanaren (Hot Spot, La Palma 2021) & Alpenvorland (glaziale Serie, Milanković) |
| `uebungsklausur-2.html` | Übungsklausur 2: Island (Rücken + Hot Spot, Laki, Eyjafjallajökull) & Trogtal (Profil, Gletscherhaushalt, Albedo) |
| `css/`, `js/` | Design und Logik |
| `assets/` | PDFs der Originalunterlagen – **wird nicht hochgeladen** (siehe `.gitignore`) |

## Auf GitHub Pages veröffentlichen

### Variante A: im Browser (ohne Git)

1. Auf [github.com](https://github.com) einloggen → oben rechts **+** → **New repository**.
2. Name z. B. `geo-vulkane-gletscher`, **Public** auswählen, **Create repository**.
3. Auf der Repo-Seite **uploading an existing file** anklicken.
4. Diese Dateien bzw. Ordner hineinziehen: `index.html`, `uebungsklausur-1.html`, `uebungsklausur-2.html`, den Ordner `css` und den Ordner `js`.
   **Nicht** den Ordner `assets` hochladen – darin sind die Originalunterlagen mit Namen.
5. Unten **Commit changes** klicken.
6. Im Repo: **Settings → Pages** → bei *Source* „Deploy from a branch“, Branch **main**, Ordner **/ (root)** → **Save**.
7. Nach 1–2 Minuten ist die Seite online unter
   `https://DEIN-NAME.github.io/geo-vulkane-gletscher/`

### Variante B: mit Git (Terminal)

```bash
git init
git add .
git commit -m "Lernzettel Vulkane & Gletscher"
git branch -M main
git remote add origin https://github.com/DEIN-NAME/geo-vulkane-gletscher.git
git push -u origin main
```

Danach wie oben unter **Settings → Pages** den Branch `main` und `/ (root)` auswählen. Der Ordner `assets/` wird dank `.gitignore` automatisch ausgelassen.

Die Warnungen „LF will be replaced by CRLF“ unter Windows sind harmlos.

## Lokal ansehen

`index.html` doppelklicken. Falls Schriften oder Design fehlen, einen kleinen Server starten:

```bash
python -m http.server 8000
```

und `http://localhost:8000` öffnen.

## Hinweis

Selbst erstellte Lernhilfe, zusammengestellt aus Unterrichtsmaterialien. Die Übungsklausuren sind keine offiziellen Klausuren. Ohne Gewähr – bei Widersprüchen gilt der Hefter.

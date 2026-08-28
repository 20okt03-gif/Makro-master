# Die .exe auf die Webseite bringen

Damit Besucher wirklich kein Python mehr brauchen, muss die fertige
`Makro_Master.exe` ins Netz. Über die normale Upload-Funktion von GitHub geht
das **nicht** – dort ist bei 25 MB Schluss, und die Datei ist rund 75 MB groß.

Der richtige Weg heißt **Release**. Dort sind bis zu 2 GB je Datei erlaubt,
und das Hochladen läuft genauso im Browser.

---

## Reihenfolge beachten

> **Erst das Release, dann die `index.html`.** Der Download-Knopf zeigt auf die
> Datei im Release. Lädst du die neue Seite hoch, bevor das Release existiert,
> bekommen Besucher wieder einen 404 – genau wie letztes Mal.

---

## Schritt 1 – Release anlegen

1. Geh in dein Repository:
   <https://github.com/20okt03-gif/Makro-master>
2. Rechts in der Seitenleiste auf **Releases** → **Create a new release**.
   (Beim ersten Mal steht dort „Create a new release" als Link.)
3. **Choose a tag** anklicken, `v8.2` eintippen und auf
   **+ Create new tag: v8.2 on publish** klicken.
4. **Release title:** `Makro-Master 8.2`
5. Ins Textfeld darunter kurz, was neu ist – zum Beispiel:

   ```
   - Läuft ohne Python: einfach herunterladen und starten
   - Premium: acht weitere Schritte, einmalig freischaltbar
   - Auf Uhrzeit warten
   ```

6. Unten der wichtigste Teil: **„Attach binaries by dropping them here or
   selecting them"**. Zieh dort
   `bauen\fertig\Makro_Master.exe` hinein und warte, bis der Balken durch ist
   (bei 75 MB dauert das je nach Leitung ein bis fünf Minuten).
7. **Publish release**.

Der Dateiname muss **genau** `Makro_Master.exe` lauten – Unterstrich, großes M
an beiden Stellen. Danach ist sie unter dieser Adresse erreichbar:

```
https://github.com/20okt03-gif/Makro-master/releases/latest/download/Makro_Master.exe
```

Das `latest` darin ist praktisch: Diese Adresse zeigt **immer auf das neueste
Release**. Beim nächsten Update legst du einfach ein neues an – der Knopf auf
der Webseite bleibt richtig, ohne dass du die `index.html` anfassen musst.

## Schritt 2 – Die Seite aktualisieren

Jetzt `index.html` hochladen (Add file → Upload files → Commit changes). Der
große Knopf zeigt danach auf die `.exe`, das ZIP mit dem Quelltext steht als
kleinerer Link darunter.

## Schritt 3 – Selbst ausprobieren

Ruf deine Seite auf einem Rechner **ohne Python** auf, klick den Knopf und
starte die heruntergeladene Datei. Erst wenn das klappt, stimmt das
Versprechen auf der Seite.

---

## Was der Besucher sieht

Beim ersten Start meldet sich Windows mit **„Der Computer wurde geschützt"**
(SmartScreen). Weg: *Weitere Informationen* → *Trotzdem ausführen*. Das
passiert bei jedem Programm ohne gekaufte Signatur; auf der Webseite steht der
Hinweis inzwischen im Installationsabschnitt, damit niemand erschrickt.

Wenn du das loswerden willst, brauchst du ein Code-Signing-Zertifikat für rund
200 € im Jahr. Bei einem Programm für 149,99 € würde ich das einplanen – eine
Warnmeldung beim allerersten Start kostet erfahrungsgemäß mehr Käufer als das
Zertifikat kostet.

---

## Später: Installationsprogramm statt einzelner Datei

Sobald du Inno Setup eingerichtet hast (siehe `bauen\BAUEN-ANLEITUNG.md`),
kannst du zusätzlich `Makro-Master-Setup.exe` an dasselbe Release hängen. Das
gibt dem Nutzer Startmenü-Eintrag und saubere Deinstallation. Dann in
`index.html` den Knopf auf

```
https://github.com/20okt03-gif/Makro-master/releases/latest/download/Makro-Master-Setup.exe
```

zeigen lassen. Beide Dateien dürfen ruhig nebeneinander im Release liegen –
manche Leute mögen lieber die Einzeldatei ohne Installation.

---

## Kurz zusammengefasst

```
Releases  →  Create a new release
Tag: v8.2  →  Titel: Makro-Master 8.2
Makro_Master.exe hineinziehen  →  Publish release
danach erst:  index.html hochladen
```

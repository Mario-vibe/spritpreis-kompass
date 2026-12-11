# Offene Punkte

- [ ] **Tankgröße von Mamas Auto klären:** Angenommen sind 50 l. Steht in der Betriebsanleitung
      (Technische Daten, Füllmengen) oder lässt sich über Modell und Baujahr nachschlagen
      (Fahrzeugschein Feld D.2/D.3 und B). Eintragen in `config.json` unter `vehicles` → Mama.
- [x] **Tankgröße Bulli:** 80 l. **Tankgröße Opel:** 48 l. Für „voll“ werden 90 % angenommen.
- [x] **Tankmenge Opel:** 30 l (Tankliste: Durchschnitt 27 l, höchstens etwa 45 l).
- [ ] **Spritpreisdeckel prüfen (nach dem 18.12.2026):**
      - Stand Kabinettsbeschluss 2.12.2026:
        - Der Tankrabatt endet zum 31.12.2026 und wird nicht verlängert. Er wird vom Deckel
          abgelöst („kein Tankrabatt in neuem Gewand“). `rabatt_end` (2027-01-01) passt so.
        - Die 12-Uhr-Regel sollte danach bestehen bleiben. Überholt, siehe unten.
        - Der erste Höchstpreis wird am Montag, 4.1.2027, berechnet und gilt ab Dienstag,
          5.1.2027, 12 Uhr, danach jeweils ab 12 Uhr des Folgetags.
        - Laufzeit bis Ende März 2027, verlängerbar um jeweils bis zu drei Monate bis
          höchstens Ende 2027.
        - Die Markttransparenzstelle setzt ihn Montag bis Freitag für E5, E10 und Diesel fest
          (Großhandelspreis + Marge + Mehrwertsteuer). Laut Berichten einige Cent niedriger als
          im Entwurf.
        - Autobahntankstellen sind jetzt einbezogen, mit höherer Marge (35 ct laut einer Quelle).
      - Stand 9.12.2026 – 12-Uhr-Regel soll fallen: Der Finanzausschuss hat zugestimmt, dass das
        Kraftstoffpreisanpassungsgesetz zum 1.1.2027 außer Kraft tritt (hängt am Gesetz zum
        Spritpreisdeckel). Danach dürfen Tankstellen wieder zu jeder Uhrzeit erhöhen. Der
        Höchstpreis soll weiter jeweils ab 12 Uhr gelten. Laufzeit des Deckels wird uneinheitlich
        berichtet (bis Ende März mit Verlängerung um bis zu drei Monate oder „Ende April“).
      - Stand 11.12.2026 – Bundestag hat beschlossen (Union und SPD dafür; Linke, AfD, Grüne
        dagegen): Die 12-Uhr-Regel tritt zum 1.1.2027 außer Kraft. Die Bundesregierung darf per
        Verordnung einen Höchstpreis festlegen; die Markttransparenzstelle berechnet ihn täglich
        (Einkaufspreis + Marge + Steuern) und überwacht ihn, Bußgeld bis 100.000 €. Konkrete
        Höchstpreise stehen noch nicht fest. Laut einem Bericht muss das Kabinett die Verordnung
        wegen der Änderungen im Bundestag neu beschließen. Laufzeit uneinheitlich (drei Monate mit
        Verlängerung oder vier Monate), Start teils mit 6. statt 5. Januar angegeben.
      - Prüfen nach dem 18.12.: Hat der Bundesrat zugestimmt? Neuer Kabinettsbeschluss? Start,
        Laufzeit und Höhe des Deckels?
      - Falls der Bundesrat zustimmt, gleich danach und vor dem 1.1.2027 umbauen:
        1. Prognose: Die Sperre „Preise steigen nur um 12 Uhr, Prognose nie über dem aktuellen
           Preis“ entfernen.
        2. Tagesgrenze: Tage laufen in der App von 12 bis 12 Uhr (Tagestief, Rückblick, Profile).
           Ohne Mittagssprung Kalendertage oder eine andere Grenze prüfen.
        3. Texte anpassen, z. B. „Bis morgen Mittag ist kaum noch Ersparnis zu erwarten“.
        4. Übergang: Die Prognose nutzt die letzten 14 Tage und mischt in den ersten zwei
           Januarwochen altes und neues Muster. Hinweis in der App erwägen.
        5. Geschlossene Tankstellen: Der graue „zuletzt“-Preis bleibt richtig, ist aber nicht
           mehr sicher der Höchstpreis beim Öffnen.
      - Klären: Veröffentlicht das Bundeskartellamt den Höchstpreis täglich in abrufbarer Form?
      - Danach entscheiden: Höchstpreis als Linie im Diagramm anzeigen und als Obergrenze in die
        Prognose einbauen. Das würde Preisspitzen kappen (derzeit der Sprung um 12 Uhr, Diesel etwa +30 ct auf
        rund 229 ct). Greenline (Autobahn) wäre ebenfalls gedeckelt, mit höherem Spielraum.
- [ ] **Prognose nach Wochentag unterscheiden (etwa Mitte Dezember 2026, wenn einige Wochenenden in den
      Daten sind):** Bisher nutzt die Prognose alle Tage gleich. Beobachtet: Am Samstag fiel Diesel
      langsamer (Tiefpunkt erst 19 bis 21 Uhr statt 17 bis 18 Uhr), am Sonntagvormittag gab es weitere
      Senkungen um 2 bis 3 ct. Bei Super E10 haben famila Quickborn und die Supermarkt-Tankstelle
      sonn- und feiertags geschlossen; die Prognose verspricht deshalb samstagabends fälschlich
      „ab etwa 7:15 Uhr günstiger“ für Sonntag. Prüfen: eigene Verläufe für Samstag und für
      Sonn-/Feiertage (Feiertage Schleswig-Holstein), Öffnungszeiten in der Prognose berücksichtigen.
- [ ] **Verzögerungsanalyse ansehen (ab etwa Anfang Januar 2027):** Wie viele Tage hinkt die
      Zapfsäule dem Großhandel hinterher? Bei nur 2 bis 3 Tagen könnten tagesaktuelle Börsendaten
      (kostenpflichtig) die Prognose verbessern, bei einer Woche oder mehr lohnt sich das nicht.
- [ ] **Historische Preise (optional):** Bei Tankerkönig nach Zugang zum Datenbestand fragen. Damit
      ließe sich die Vergangenheit sofort auffüllen statt über Wochen zu sammeln.
- [ ] **Benachrichtigungen aufs Handy (nach der Testphase entscheiden):** Meldung bei günstigem Preis,
      z. B. gegen 10:30 Uhr, höchstens einmal am Tag, wenn die sinnvollste Tankstelle zu den günstigsten
      20 % der letzten 30 Tage gehört. Wege: App „ntfy“ (einfach, empfohlen) oder Web-Push direkt aus der
      Web-App (aufwendiger). Offen: eigener Kanal für Mama (E10)? Uhrzeit?
- [ ] **Schlüssel des Raspberry Pi erneuern bis 23.02.2027:** Der Fine-grained Token für den Anstoß alle
      10 Minuten läuft an diesem Tag ab. Etwa Mitte Februar bei GitHub einen neuen erstellen (gleiche
      Einstellungen: nur dieses Repository, nur „Actions: Read and write“) und auf dem Pi in
      `~/.config/spritpreis/github-token` ersetzen. Danach den alten Schlüssel bei GitHub löschen.
- [ ] **Routenplanung mit Grenz-Tipp (Idee, erst bei einer längeren Fahrt angehen):** Start und Ziel
      eingeben, günstige Tankstellen am deutschen Abschnitt der Strecke mit Umwegkosten anzeigen,
      hervorgehoben die letzten vor der Grenze (Rückreise: die ersten danach). Optional einen selbst
      recherchierten Auslandspreis eintragen und vergleichen, ob Volltanken vor der Grenze lohnt.
      Technik: kostenloser Cloudflare Worker als Vermittler, der den Tankerkönig-Schlüssel und den
      Schlüssel eines Routendienstes (z. B. openrouteservice) geheim hält und nichts speichert.
      Tankerkönig kennt nur Deutschland, ausländische Preise werden nicht eingebunden.
      Aufwand: Worker klein, Routenplanung etwa zwei Sitzungen. Vorher klären: zulässige Zahl der
      Tankerkönig-Abfragen pro Route. Zuerst einen Entwurf zeigen.

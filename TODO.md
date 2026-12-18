# Offene Punkte

- [ ] **Tankgröße von Mamas Auto klären:** Angenommen sind 50 l. Steht in der Betriebsanleitung
      (Technische Daten, Füllmengen) oder lässt sich über Modell und Baujahr nachschlagen
      (Fahrzeugschein Feld D.2/D.3 und B). Eintragen in `config.json` unter `vehicles` → Mama.
- [x] **Tankgröße Bulli:** 80 l. **Tankgröße Opel:** 48 l. Für „voll“ werden 90 % angenommen.
- [x] **Tankmenge Opel:** 30 l (Tankliste: Durchschnitt 27 l, höchstens etwa 45 l).
- [x] **12-Uhr-Regel und Spritpreisbremse beschlossen (Bundesrat 18.12.2026):** Die 12-Uhr-Regel
      entfällt zum 1.1.2027. Spritpreisbremse: Die Markttransparenzstelle berechnet Montag bis
      Freitag Höchstpreise für E5, E10 und Diesel (Großhandel aus der 2. bis 4. teuersten von elf
      Tanklagerregionen, 7 Tage; Marge E5 15,3 ct, E10 12,2 ct, Diesel 16,1 ct; plus Steuern), gültig
      jeweils ab 12 Uhr des Folgetags, Freitagswert bis Montag. Erste Veröffentlichung 5.1., gültig ab
      6.1.2027 12 Uhr, zunächst bis Ende April 2027, verlängerbar bis Ende 2027. Autobahn +35 ct.
      Länder dürfen regional abweichen. Bußgeld bis 100.000 €. Tankrabatt endet zum 31.12.2026.
      In der App umgesetzt (18.12.2026, Daten in `config.json` unter `regeln`):
      - Prognose: ab 1.1. keine Sperre „nie über dem aktuellen Preis“ mehr; nur noch Tage ab 2027,
        sobald es mindestens drei sind, bis dahin Hinweis „unsicher“.
      - Texte (Empfehlung, Uhr, Tagesprofil, Mama, Methodik) und Hinweiskasten je nach Datum.
      - Tagesgrenze bleibt 12 bis 12 Uhr, weil der Höchstpreis jeweils ab 12 Uhr gilt.
- [ ] **Höchstpreise in die App holen (ab 5.1.2027):** Prüfen, wo und in welcher Form die
      Markttransparenzstelle die Höchstpreise veröffentlicht (Bundeskartellamt, evtl. über
      Tankerkönig). Dann als Linie in die Diagramme und als Obergrenze in die Prognose. Prüfen, ob die
      Laufzeit verlängert wird (`deckel_ende` in `config.json`).
- [ ] **Neues Tagesmuster ansehen (ab etwa Mitte Januar 2027):** Wie verlaufen die Preise ohne
      12-Uhr-Regel und mit Höchstpreis? Texte und Faustregeln in der App danach anpassen.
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

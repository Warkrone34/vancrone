# Varkeep Startseiten-Leitfaden & Funktionsübersicht

> Dieses Dokument ist das offizielle Benutzerhandbuch zu Startbildschirm, Garantieverwaltung, Tools und Sicherheitsfunktionen von Varkeep. Letzte Aktualisierung: 24. Dezember 2026.

---

## 1. Überblick & Offline-First-Architektur

Varkeep ist ein unabhängiges digitales Inventar und ein Tresor, der Garantiefristen, Rückgabefristen, Rechnungen und Eigentumsnachweise für Ihre Einkäufe verwaltet. Die aktuelle Version ist kostenlos: Alle Funktionen stehen ohne Einschränkungen zur Verfügung, es gibt keine Werbung und keine In-App-Käufe.

- **Offline & lokale Speicherung:** Ihre Einträge, Rechnungen und Fotos verlassen Ihr Gerät nie; es gibt keinen Varkeep-Server, kein Benutzerkonto und keine Cloud-Datenbank. Die App enthält kein Firebase-, Crashlytics-, Werbe- oder Drittanbieter-Analyse-SDK (siehe Datenschutzerklärung).
- **Verschlüsselter lokaler Tresor:** Ihre Einträge werden in einer mit AES-256 verschlüsselten Datenbank (SQLCipher) gespeichert. Rechnungsfotos, Dokumente und Videos liegen im privaten Speicherbereich der App auf Ihrem Gerät.
- **Eigenverantwortung & Sicherungen:** Da Ihre Daten nur auf Ihrem Gerät existieren, sind Sie für regelmäßige Sicherungen verantwortlich. Geht Ihr Gerät verloren, wird es zurückgesetzt oder beschädigt, kann der Entwickler Ihre Daten nicht wiederherstellen. Speichern Sie über **Einstellungen > Datenverwaltung > Backup (Exportieren)** eine verschlüsselte `.vcb`-Datei – auf Wunsch mit Passwort – an einem Ort Ihrer Wahl und holen Sie sie mit **Wiederherstellen (Importieren)** auf dasselbe oder ein neues Telefon zurück.

---

## 2. Obere App-Leiste

- **Kalender:** Das Kalendersymbol öffnet einen Monatskalender mit den Ablaufdaten Ihrer Garantien. Tippen Sie auf einen Tag, um die an diesem Tag ablaufenden Produkte zu sehen. Wiederkehrende Dokumente und Abos erscheinen in jedem Zeitraum.
- **Benutzerhandbuch & FAQ:** Das Fragezeichensymbol öffnet Antworten zu Sicherungen, Datenschutz, Scannen, Berichten und mehr.
- **Einstellungen:** Das Zahnradsymbol öffnet die Einstellungen (beschrieben am Ende von Abschnitt 8).
- **Auswahlmodus:** Halten Sie eine Garantiekarte gedrückt, um die Auswahl zu starten. Die obere Leiste zeigt dann die Anzahl der ausgewählten Produkte und ermöglicht es, alle auf einmal in den Papierkorb zu verschieben oder die Auswahl abzubrechen.

---

## 3. Karte „Erfasste Produkte“

Die Karte oben in der Liste zeigt den Gesamtwert Ihrer erfassten Produkte.

- **Summen je Währung:** Beträge werden für jede Währung getrennt addiert (z. B. ₺, $, €, ¥); Währungen werden nicht ineinander umgerechnet.
- **Aufschlüsselung:** Tippen Sie auf die Karte, um die Aufschlüsselung nach Währungen ein- oder auszublenden.

---

## 4. Suchen, Sortieren & Filtern

- **Suchleiste:** Filtert die Liste während der Eingabe nach Produktname oder Kategorie. Mit Schaltfläche zum schnellen Löschen.
- **Sortier-Chips:** **Hinzugefügt am**, **Ablaufdatum** und **Name**. Tippen Sie erneut auf den aktiven Chip, um die Reihenfolge umzukehren.
- **Währungsfilter:** Zeigt **Alle Produkte** oder nur die Produkte einer bestimmten Währung.

---

## 5. Garantiekarten

Jede Karte zeigt Produktbild oder Symbol, Produktname, Kategorie (Elektronik, Kleidung & Mode, Haus & Wohnen, Automobil, Körperpflege, Sonstiges), Preis und ein Countdown-Abzeichen:

- **Themenfarbe:** 30 Tage oder mehr verbleibend.
- **Gelb (im hellen Design dunkler Bernstein):** weniger als 30 Tage verbleibend.
- **Rot:** weniger als 3 Tage verbleibend. In den letzten 24 Stunden zählt das Abzeichen in Stunden, Minuten und Sekunden herunter.
- **Dunkelrot:** Die Garantie ist abgelaufen.
- **Graues Etikett „Beleg“:** ein Eintrag ohne Enddatum. Er zeigt keinen Countdown.

Tippen Sie auf eine Karte, um die Produktdetails zu öffnen; halten Sie sie gedrückt, um den Auswahlmodus zu starten. Garantieenddaten enthalten auch eine per QR-Übertragung übernommene zusätzliche Garantiezeit.

---

## 6. Produkte hinzufügen (+-Schaltfläche)

Die `+`-Schaltfläche unten rechts bietet drei Optionen:

- **Manuell hinzufügen:** Ein Formular für Produktname, Symbol, Preis und Währung, Kategorie, Ablaufdatum und **Rückgaberecht** (1–90 Tage, standardmäßig 14). Bleibt das Enddatum leer, wird der Eintrag als Beleg gespeichert: Der Preis zählt zum Gesamtwert und die Rückgabe-Erinnerung funktioniert, in Garantiezahlen, Kalender und Ablauf-Erinnerungen erscheint er nicht. Die übrigen Felder sind optional und stehen in den Kästchen unter **Details**. Dort fügen Sie mit **Beleg** bis zu 5 Fotos oder PDFs auf einmal hinzu (große Fotos werden automatisch verkleinert, PDFs bis 50 MiB), dazu ein Produktbild und ein Beweisvideo; außerdem halten Sie fest, wo die Papierkopie aufbewahrt wird. Der **Serien-Eingabemodus** lässt das Formular nach dem Speichern geöffnet, sodass Sie mehrere Produkte nacheinander erfassen können.
- **Mit einem Satz hinzufügen:** Schreiben Sie in das Feld über dem Formular in beliebiger Reihenfolge, was Sie wissen, z. B. *Kühlschrank 24 Monate 1.200 €*. Varkeep erkennt Name, Preis, Kauf- und Enddatum, Rückgabefrist und Aufbewahrungsort und füllt die Felder beim Schreiben aus. Bitte vor dem Speichern prüfen. Dieses Feld befindet sich in der Testphase. Mit **Einsprechen** können Sie auch diktieren; Ihre Stimme wird nur auf Ihrem Telefon in Text umgewandelt, auf Telefonen ohne diese Unterstützung ist die Funktion aus.
- **Garantie-Scan:** Fotografieren oder wählen Sie einen Kassenbon, eine Rechnung oder ein Garantiedokument. Der Text wird auf Ihrem Gerät gelesen, und Produktname, Preis, Währung und Daten werden vorgeschlagen; nicht eindeutig angegebene Werte werden als „Geschätzt“ markiert. Gleichen Sie die Felder vor dem Speichern immer mit dem Original ab. Das gescannte Bild wird den Dokumenten des Produkts hinzugefügt.
- **Thermobeleg-Retter:** Macht verblasste Thermobelege besser lesbar: Schatten und Flecken werden entfernt, blasse Buchstabenstriche vom Bildrauschen getrennt und nachgedunkelt; vollständig verschwundener Text lässt sich nicht zurückholen und bewahrt die Ergebnisse in einem eigenen Archiv auf.

Beim Herunterscrollen erscheint eine Schaltfläche, die Sie an den Anfang der Liste zurückbringt.

---

## 7. Produktdetails

- **Rechnungen & Dokumente:** Alle angehängten Fotos und PDFs; tippen Sie auf eines, um es in voller Größe anzusehen oder das PDF zu öffnen.
- **Mögliche Rückgabe Aktiv:** Zeigt die verbleibenden Tage der von Ihnen eingegebenen Rückgabefrist. Rückgabebedingungen variieren je nach Land und Kategorie.
- **Beweisvideo:** Das mit Zeitstempel versehene Beweisvideo abspielen oder herunterladen.
- **Zum Kalender hinzufügen:** Übergibt das Enddatum als fertigen Termin an die Kalender-App Ihres Telefons. Auch auf der Bearbeitungsseite eines Dokuments verfügbar.
- **Serviceverlauf:** Serviceeinträge mit Titel, Beschreibung und Kosten hinzufügen.
- **Optionsmenü:** **Bearbeiten**, **Teilen / Verkaufsanzeige** (kopiert einen fertigen Verkaufstext), **PDF-Zertifikat erstellen**, **Beweisvideo teilen**, **Per QR senden** (an ein anderes Handy), **Wo ist die physische Kopie?** und **Löschen** (verschiebt das Produkt in den Papierkorb).

---

## 8. Untere Navigationsleiste

- **Garantien (Start):** Ihre Inventarliste und die Karte „Erfasste Produkte“.
- **Dokumente:** Behalten Sie ablaufende Dokumente und Termine im Blick, etwa Hauptuntersuchung, Reisepass, Verträge oder Wartung. Jeder Eintrag hat Titel, Kategorie, optionales Kurzlabel, Ablaufdatum, Erinnerungsvorlauf, Notiz und bis zu 5 Fotos oder PDFs. Monatliche und vierteljährliche Einträge wie Abos erneuern sich von selbst. Halten Sie einen Eintrag gedrückt, um mehrere Dokumente auszuwählen und gemeinsam zu löschen.
- **Analysen:** Gesamter Produktwert, nahende Ablaufdaten, Anzahl der Produkte, durchschnittliche Garantielebensdauer, wertvollstes Produkt, Kategorieverteilung und monatliche Einträge der letzten 6 Monate. Belege werden getrennt von Garantien gezählt. Alle Berechnungen erfolgen auf Ihrem Gerät.
- **Tools:**
  - **Per QR empfangen:** Scannen Sie den QR-Code auf dem sendenden Telefon, um das Produkt hinzuzufügen. Der QR-Code enthält Produktname, Preis, Währung, Daten, zusätzliche Garantiezeit und Kategorie in lesbarer Form; Fotos und Dokumente werden nicht übertragen. Der Code gilt 10 Minuten; er ist nicht signiert und beweist nicht, wer ihn gesendet hat. Fügen Sie nur Codes von Personen hinzu, die Sie kennen.
  - **Thermobeleg-Retter**
  - **Produktliste teilen:** Teilt alle Produkte als PDF- oder Excel-Datei (CSV).
  - **Produktvideo** erklärt die Funktion für Beweisvideos; **App-Farbe** übernimmt die angetippte Farbe sofort.
  - **Fristen- & Datumsrechner:** Addiert 14 Tage, 6 Monate oder 1, 2, 3, 5 bzw. 10 Jahre zu einem Startdatum und zeigt Enddatum und verbleibende Tage; das Ergebnis lässt sich als neue Garantie oder neues Dokument speichern.
- **Einstellungen (Zahnradsymbol oben rechts):**
  - **Allgemein:** Design (Systemstandard, hell, dunkel), Themenakzent, animierter Hintergrund, Sprache, Benachrichtigungen und Erinnerungseinstellungen.
  - **Datenverwaltung:** App-Sperre (Fingerabdruck, Gesicht oder Displaysperre), Backup (Exportieren), Wiederherstellen (Importieren), Papierkorb (Produkte wiederherstellen oder endgültig löschen) und Alle Daten löschen (mit doppelter Bestätigung).
  - **Über:** Fehler melden & Feedback, Rechtliche Hinweise & Datenschutz und Version.

---

## 9. Benachrichtigungen & Startbildschirm-Widget

- **Erinnerungen:** Mit Benachrichtigungsberechtigung erinnert Varkeep Sie 30, 7, 3 und 1 Tag vor Garantieende und am letzten Tag, 2 Tage vor Ende einer Rückgabefrist sowie regelmäßig an eine Sicherung. Tipps und saisonale Nachrichten kommen höchstens zweimal pro Woche. Manche Telefone stoppen Apps, die lange nicht geöffnet werden; **Einstellungen > Erinnerungseinstellungen** zeigt, was blockiert ist, und führt zur richtigen Stelle.
- **Dokumenterinnerungen:** Für Einträge unter „Dokumente“ erinnert Varkeep Sie zum gewählten Vorlauf, 7 Tage und 1 Tag vorher sowie am Ablauftag.
- **Widgets:** Drei Widgets stehen für den Startbildschirm bereit: **Tresor-Übersicht** (wie viele Produkte sicher, bald ablaufend oder abgelaufen sind), **Nächste Fristen** (die Einträge mit dem frühesten Ablauf; ein Tipp öffnet den Eintrag) und **Schnellaktionen** (Beleg scannen, Garantie oder Dokument hinzufügen). Sie übernehmen die in der App gewählte Farbe.

---

## 10. Sicherheitshinweise

- **Gerootete Geräte:** Werden Anzeichen für Root-Zugriff erkannt, zeigt Varkeep eine Warnung; Sie können auf eigenes Risiko fortfahren oder die App beenden.
- **App-Sperre:** Ist sie aktiv, verlangt Varkeep bei jedem Start und nach mehr als einer Minute im Hintergrund eine Bestätigung. Die Prüfung übernimmt Android. Widgets auf dem Startbildschirm werden nicht gesperrt.
- **Verlorener Verschlüsselungsschlüssel:** Wird der Verschlüsselungsschlüssel des Telefons unbrauchbar, bewahrt Varkeep die nicht lesbaren Einträge in einem separaten Ordner auf und bietet an, eine Sicherung wiederherzustellen oder mit einem leeren Tresor zu beginnen.

---

## 11. Support & Feedback

- Über **Einstellungen > Über > Fehler melden & Feedback** können Sie Fehlerberichte oder Vorschläge senden (höchstens zwei pro Tag). Ihre E-Mail-App öffnet sich mit Ihrer Nachricht sowie grundlegenden Geräte- und App-Versionsinformationen; von dort senden Sie sie an den Entwickler.
- Sie erreichen den Entwickler auch über den verifizierten Eintrag im Google Play Store.
- *Zum Schutz vor Spam-Crawlern und automatisierten Bots werden in diesem Leitfaden bewusst keine E-Mail-Adressen im Klartext veröffentlicht.*

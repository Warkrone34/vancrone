# Datenschutzerklärung & Datensicherheit

> Dieses Dokument ist die vollständige deutsche Erklärung zu den Datenverarbeitungsgrundsätzen, Sicherheitsmaßnahmen und Datenschutzstandards der Anwendung Varkeep. Letzte Aktualisierung: 25. Dezember 2026.

**Versionshinweis:** Varkeep hieß früher Vancrone. Dieses Dokument beschreibt Version 1.2.0 und neuer. Version 1.1.7 und älter haben die Internetberechtigung und enthalten Google Firebase Crashlytics: Bei einem Fehler werden Stacktrace, Gerätemodell, Android- und App-Version, eine zufällige Installationskennung und der Zeitpunkt des Fehlers zur Fehlerbehebung automatisch erhoben und an Google (Google Ireland Limited / Google LLC) übermittelt, das auch Server im Ausland betreibt; sie werden 90 Tage gespeichert und enthalten Ihre Einträge nicht. In diesen Versionen können Sie dies unter Einstellungen > Info mit dem Schalter für Absturzberichte ausschalten; mit dem Update auf 1.2.0 endet diese Erhebung vollständig.

## 1. Einleitung

Diese Datenschutzerklärung beschreibt den Umgang mit Informationen im Zusammenhang mit der Android-Anwendung Varkeep. Wir haben diese Erklärung auf einem zentralen Grundsatz aufgebaut: Wir, der Entwickler, sehen, erfassen oder speichern Ihre persönlichen Inventardaten, Garantien, Rechnungen oder Fotos zu keinem Zeitpunkt. Diese Erklärung erläutert die technischen Details und beschreibt die begrenzten technischen Daten, die über die in die App eingebundenen Google-Dienste erhoben werden, sowie die Angaben, die Sie selbst über das Feedback-Formular senden.

Verantwortlicher: Varkeep wird von dem unabhängigen Einzelentwickler Ömer Faruk SAĞLAM entwickelt und veröffentlicht (im Folgenden „Entwickler“), der Verantwortlicher ist. Der Entwickler ist unter vancrone.app@gmail.com erreichbar; verifizierte Angaben zum Herausgeber sind im Google Play Store einsehbar. Da Ihre Garantieeinträge, Rechnungsbelege und Fotos ausschließlich im lokalen Speicher Ihres eigenen Geräts verbleiben, empfängt der Entwickler diese Daten niemals und agiert nicht als Verantwortlicher hierfür. Der Entwickler ist ausschließlich für die in Abschnitt 7 beschriebenen begrenzten Daten verantwortlich: Nachrichten, die Sie per Feedback-E-Mail senden.

## 2. Unser Ansatz: Konsequente Offline-First-Architektur

Varkeep basiert auf dem Prinzip „Offline-First“. Es existiert kein zentraler Varkeep-Server, der Produktinformationen, Preise, Termine, Notizen, Rechnungsfotos oder Videobeweise speichert, indexiert oder verarbeitet. Dies ist eine bewusste architektonische Entscheidung („Privacy by Design“).

## 3. Daten, die wir nicht erfassen

Wir erfassen, übertragen, verkaufen, vermieten oder verarbeiten unter keinen Umständen:

- Ihre Bestands- und Garantiedaten (Namen, Preise, Fristen, Rückgabefristen, Serviceeinträge, Notizen);
- Ihre Dokument- und Fristeneinträge (z. B. Hauptuntersuchung, Reisepass, Verträge oder Wartung) samt Anhängen;
- Ihre Rechnungsfotos oder Tresor-Videobeweise;
- Von der App auf Ihrem Gerät berechnete Übersichten zu Gesamtwert, Kategorien und Ablaufdaten.

Diese Daten werden ausschließlich von Ihnen lokal generiert und verbleiben auf Ihrem Endgerät, bis Sie diese eigenhändig exportieren oder teilen.

## 4. Lokal auf Ihrem Gerät gespeicherte Daten

Ihre Einträge (Produktnamen, Preise, Termine, Rückgabefristen, Serviceeinträge, Dokument- und Fristeneinträge sowie Notizen zum Aufbewahrungsort von Papierdokumenten) werden in einer lokalen Datenbank auf Ihrem Gerät gespeichert und mit SQLCipher per AES-256 verschlüsselt. Der Datenbankschlüssel wird auf Ihrem Gerät erzeugt und in EncryptedSharedPreferences abgelegt, geschützt durch einen Schlüssel im Android Keystore (auf unterstützten Geräten hardwaregestützt). Rechnungsfotos, Produktbilder und Videobeweise werden im privaten Speicherbereich der App abgelegt, den Android von anderen Apps abschottet und mit der geräteeigenen Speicherverschlüsselung schützt; Varkeep verschlüsselt diese Mediendateien nicht zusätzlich. Auf gerooteten Geräten können andere Apps diese Schutzmaßnahmen möglicherweise umgehen. Der Bereich „Dokumente“ verlangt weder Ausweisnummern noch Gesundheitsangaben oder andere sensible Daten; wir raten von deren Eingabe ab. Geben Sie sie dennoch ein, bleiben sie ausschließlich auf Ihrem Gerät.

App-Sperre und Kalender: Wenn Sie die App-Sperre in den Einstellungen aktivieren, übernimmt Android die Prüfung. Varkeep sieht und speichert weder Fingerabdruck noch Gesicht oder Displaysperre, sondern erfährt nur, ob die Prüfung erfolgreich war. „Zum Kalender hinzufügen“ öffnet die Kalender-App Ihres Telefons mit dem Namen und dem Enddatum des Eintrags; Varkeep kann Ihren Kalender nicht lesen. Speichern Sie den Termin, gelten die Regeln der gewählten Kalender-App; bei synchronisierten Kalendern kann er auch in die Cloud kopiert werden.

Kamera und Mikrofon: Die Kamera wird nur verwendet, wenn Sie ein Foto, einen Dokumentenscan, einen QR-Scan oder ein Beweisvideo starten; das Mikrofon nur während der Aufnahme eines Beweisvideos oder wenn Sie im Feld „Was haben Sie gekauft?“ auf „Einsprechen“ tippen. Für die Spracheingabe wird die geräteinterne Spracherkennung von Android verwendet: Varkeep zeichnet Ihre Stimme nicht auf, speichert sie nicht und erhält nur den erkannten Text. Bietet Ihr Telefon keine geräteinterne Erkennung (Versionen vor Android 12 und einige Modelle), wechselt Varkeep nicht zu einer Online-Erkennung; die Spracheingabe bleibt aus. Benötigt eine Sprache ein Offline-Sprachpaket, lädt Android es selbst. Die Mikrofontaste Ihrer Tastatur gehört zu Ihrer Tastatur-App und unterliegt deren Datenschutzregeln.

## 5. Verschlüsselte manuelle Sicherung über das Storage Access Framework (SAF)

Varkeep enthält keine Google Drive API-Synchronisation und nutzt keine Cloud-Server. Stattdessen wird eine lokale Sicherungsfunktion über Androids Storage Access Framework (SAF) bereitgestellt:

- Manuelle verschlüsselte Sicherung: Wenn Sie in den Einstellungen eine Sicherung erstellen, werden Ihre Datenbank, Ihre Garantie-Medien (Rechnungsfotos, Produktbilder, Videobeweise) und mit dem Thermobeleg-Retter gespeicherte Bilder in einer einzelnen Archivdatei zusammengefasst und mittels AES-256-GCM verschlüsselt (.vcb).
- Optionales Sicherungspasswort: Wenn Sie ein Sicherungspasswort festlegen, wird der Schlüssel aus diesem Passwort abgeleitet (PBKDF2-HMAC-SHA256, 600.000 Iterationen), und die Datei lässt sich ohne das Passwort nicht öffnen. Der Entwickler kann ein vergessenes Passwort nicht wiederherstellen. Ohne Passwort wird die Datei mit einem in die App eingebauten Schlüssel verschlüsselt: Sie können sie weiterhin auf jedem Gerät wiederherstellen, aber jeder, der sowohl die Datei als auch die Varkeep-App besitzt, kann sie ebenfalls öffnen. Wir empfehlen ein Passwort, insbesondere wenn Sie die Sicherung an einem geteilten Ort oder in einem Cloud-Speicher aufbewahren.
- Vollständige Kontrolle: Diese Datei wird ausschließlich an dem Speicherort abgelegt, den Sie über die SAF-Dateiauswahl bestimmen (z. B. Gerätespeicher, SD-Karte, USB-Stick oder PC).
- Kein Serverzugriff: Diese Sicherungsdatei wird von Varkeep niemals an Server des Entwicklers oder Dritter übertragen. Die Aufbewahrung, Sicherung und der Schutz dieses Archivs obliegen ausschließlich dem Benutzer.

## 6. Von Varkeep genutzte Dienste Dritter

Varkeep fordert die Internetberechtigung von Android nicht an; die App selbst kann daher keine Daten über ein Netzwerk senden oder empfangen. Von den folgenden Google-Komponenten laufen die Funktionen der Google Play-Dienste getrennt von Varkeep in einem eigenen Prozess von Google.

- Drittanbieter-Absturzberichte / Analyse (KEINE ab v1.2.0): Ab Version 1.2.0 wurden Google Firebase Crashlytics und das google-services-Plugin vollständig aus der App entfernt. Die App enthält keine Absturzbericht-, Analyse- oder Werbe-SDKs von Drittanbietern.
- Google ML Kit und Google Play-Dienste — Belegerkennung auf dem Gerät (OCR), Dokumenten- und QR-Scanner: Das Texterkennungsmodell für Deutsch, Englisch, Spanisch und Türkisch ist in der App enthalten und läuft auf Ihrem Gerät. Dokumentenscanner, QR-Scanner und das nur bei Auswahl von Chinesisch oder Japanisch heruntergeladene Modell werden von den Google Play-Diensten bereitgestellt. Ihre Bilder und Texte werden auf Ihrem Gerät verarbeitet und nicht auf Google-Server hochgeladen. Die Google Play-Dienste können begrenzte Geräte- und Diagnosedaten zur Nutzung dieser Funktionen (etwa Gerätemodell, Geräte- oder Installationskennung, Leistungs- und Fehlerwerte) gemäß der Datenschutzerklärung von Google an Google senden; sie enthalten weder Ihre Bilder noch Ihre Texte und erreichen den Entwickler nicht.
- Werbung und Käufe (KEINE): Varkeep zeigt keine Werbung, enthält kein Werbe-SDK, bietet keine In-App-Käufe an und verbindet sich nicht mit der Google Play-Abrechnung.
- Bewertungsfenster von Google Play: Nachdem Sie die App eine Weile genutzt haben, kann das Bewertungsfenster von Google Play erscheinen. Bewertung und Kommentar gehen direkt an Google Play; Varkeep erfährt nicht, was Sie im Fenster getan haben.

## 7. Keine serverseitige Infrastruktur; Feedback-Formular

Varkeep betreibt keine eigenen Server. Der Entwickler unterhält kein Backend, keine Benutzerkonten und keine Remote-Datenbank für Ihre Einträge. Abgesehen von den in Abschnitt 6 genannten Google-Diensten verlassen Daten Ihr Gerät nur, wenn Sie dies selbst veranlassen:

- Feedback: Wenn Sie unter Einstellungen > „Fehler melden & Feedback“ auf Senden tippen, überträgt die App selbst nichts; sie öffnet Ihre eigene E-Mail-App mit einer vorbereiteten E-Mail an vancrone.app@gmail.com, die Ihre Nachricht, Gerätehersteller und -modell, Android-Version und App-Version enthält. Sie können die E-Mail vor dem Senden prüfen und bearbeiten; sie erreicht das Gmail-Postfach (Google) des Entwicklers zusammen mit Ihrer E-Mail-Adresse nur, wenn Sie sie von Ihrem eigenen E-Mail-Konto senden. Diese Angaben werden nur zur Beantwortung und zur Behebung des gemeldeten Problems verwendet und nur so lange aufbewahrt, wie es dafür erforderlich ist. Bitte geben Sie in Feedback-Nachrichten keine sensiblen personenbezogenen Daten an.
- Export und Teilen: PDF-/CSV-Berichte, Sicherungen und von Ihnen geteilte Dateien gelangen nur an das von Ihnen gewählte Ziel.
- Per QR senden: Der Code enthält Produktname, Preis, Währung, Daten, zusätzliche Garantiezeit und Kategorie und wird nur erstellt, wenn Sie diese Ansicht öffnen. Jeder, der den Code sieht, kann ihn lesen; deshalb gilt er 10 Minuten, und Screenshots sind währenddessen gesperrt.

## 8. Technische Sicherheitsmaßnahmen

Neben der lokalen AES-256-Verschlüsselung der Datenbank verwendet Varkeep parametrisierte Datenbankabfragen gegen SQL-Injection, dekodiert und verkleinert Bilder auf dem Gerät, bevor sie an die lokale OCR übergeben werden, prüft vor einer Wiederherstellung die Integrität der Sicherung (authentifizierte AES-GCM-Verschlüsselung und SHA-256-Prüfsummen der archivierten Dateien) und warnt Sie, wenn Anzeichen für Root-Zugriff erkannt werden. Kein Softwaresystem ist jedoch unüberwindbar; für die Sicherheit Ihres Geräts bleiben Sie selbst verantwortlich.

## 9. Datenspeicherung und Nutzerkontrolle

Da alle Daten lokal gespeichert sind, besitzen Sie die uneingeschränkte Kontrolle:

- Option „Alle Daten löschen“: Löscht alle Garantie-, Service-, Dokument- und Fristeneinträge in Ihrer lokalen verschlüsselten Datenbank samt zugehörigen Rechnungsfotos, Produktbildern und Videobeweisen dauerhaft und unwiderruflich. Ebenso werden mit dem Thermobeleg-Retter gespeicherte Bilder sowie im privaten App-Speicher verbliebene Mediendateien ohne zugehörigen Eintrag und temporäre Kameraaufnahmen gelöscht.
- Deinstallation der App: Veranlasst das Betriebssystem zur vollständigen und dauerhaften Bereinigung des App-Speichers.
- Der Entwickler besitzt keine Kopien Ihrer Einträge; eine Wiederherstellung gelöschter Einträge ist ausgeschlossen. Exportierte Sicherungsdateien verbleiben an ihrem Speicherort, bis Sie sie löschen.
- Feedback-Nachrichten werden nur für den in Abschnitt 7 genannten Zeitraum aufbewahrt.

## 10. Schutz der Privatsphäre von Kindern

Varkeep richtet sich nicht an Kinder unter 13 Jahren; es werden wissentlich keine Daten von Kindern erhoben.

## 11. Wahlmöglichkeiten des Nutzers

- Werbung und Werbe-ID: Die aktuelle Version zeigt keine Werbung und erfasst Ihre Werbe-ID nicht.
- Absturzberichte (v1.2.0): Da Firebase Crashlytics entfernt wurde, ist kein In-App-Schalter mehr erforderlich. Systemseitige Android-Vitals-Diagnosen unterliegen ausschließlich Ihren Android- und Google-Play-Einstellungen.
- Sicherung: Manuelle verschlüsselte Sicherungen (.vcb) können jederzeit über die Einstellungen mittels SAF exportiert, mit einem Sicherungspasswort geschützt oder wiederhergestellt werden.
- Datenlöschung: Jederzeit über Einstellungen > „Alle Daten löschen“ möglich.

## 12. Internationale Datenübermittlung

Die App selbst übermittelt keine Daten ins Ausland. Wenn Sie uns eine E-Mail schreiben, wird Ihre Nachricht im Gmail-Postfach des Entwicklers gespeichert, also auf der Infrastruktur von Google, deren Server sich außerhalb Ihres Landes (einschließlich der USA) befinden können; das Schutzniveau dort ist möglicherweise nicht gleichwertig. Dies beschränkt sich auf gelegentliche, von Ihnen begonnene Korrespondenz und auf das, was Sie schreiben. Wenn Sie das nicht möchten, senden Sie keine E-Mail: Alle Funktionen der App stehen auch ohne Kontakt zu uns zur Verfügung. Für Daten, die Google Play und die Google Play-Dienste verarbeiten, gelten die Bedingungen von Google.

## 13. Datenschutzrechte

Nach der DSGVO und vergleichbaren Gesetzen stehen Ihnen Rechte auf Auskunft, Berichtigung, Löschung und Widerspruch zu. Da Ihre Inventardaten den Entwickler niemals erreichen, üben Sie diese Rechte für diese Inhalte unmittelbar auf Ihrem Endgerät aus. Für Feedback-Nachrichten wenden Sie sich an vancrone.app@gmail.com.

## 14. Regionale Bestimmungen

- EWR, Großbritannien und Schweiz: Rechtsgrundlage für die Beantwortung Ihres Feedbacks sind berechtigte Interessen (Art. 6 Abs. 1 lit. f DSGVO). Sie können der Verarbeitung auf Grundlage berechtigter Interessen widersprechen und Beschwerde bei der zuständigen Aufsichtsbehörde einlegen.
- USA: Es findet kein Verkauf oder Teilen personenbezogener Daten im Sinne des CCPA statt.
- Türkei: Anfragen nach KVKK Art. 11 können an vancrone.app@gmail.com gerichtet werden und werden spätestens innerhalb von 30 Tagen kostenlos abgeschlossen; Einzelheiten stehen in der KVKK-Aufklärung.

Varkeep wird von einem unabhängigen Einzelentwickler betrieben; allgemeine Supportanfragen per E-Mail werden im Rahmen der personellen Verfügbarkeit innerhalb angemessener Fristen bearbeitet.

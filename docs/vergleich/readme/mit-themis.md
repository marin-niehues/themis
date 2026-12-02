## R1

Das Deployment ist am Health-Check gescheitert, weil in der Produktionsumgebung die neue Umgebungsvariable `DATABASE_URL` fehlt. Ohne sie wartet der Dienst beim Start 30 Sekunden auf die Datenbank und bricht dann ab. Der Health-Check ist deshalb dreimal mit Zeitüberschreitung fehlgeschlagen. Der Build selbst ist durchgelaufen.

In Staging ist `DATABASE_URL` gesetzt, deshalb ist der Fehler dort nicht aufgetreten. Ich habe noch nichts geändert. Ob die vorige Version in Produktion noch läuft, habe ich nicht geprüft.

Damit das nächste Deployment durchgeht, muss `DATABASE_URL` in Produktion gesetzt sein. Dafür brauchst du den Verbindungsstring der Produktionsdatenbank. Der Wert aus Staging zeigt auf die Staging-Datenbank und passt deshalb nicht. Soll ich die Variable setzen und das Deployment neu starten, sobald du mir den Wert gibst?

## R2

Betreff: Ihre Espressobohnen kommen erst am Dienstag

Liebe Frau Brandt,

leider kommen Ihre bestellten 10 kg Espressobohnen erst am Dienstag und damit später als zugesagt. Geplant war die Lieferung für Freitag. Unsere Röstmaschine muss repariert werden. Bis die Reparatur abgeschlossen ist, können wir nicht rösten.

Es tut mir leid, dass Sie dadurch länger warten müssen. Als Ausgleich legen wir der Lieferung 1 kg Filterkaffee kostenlos bei.

Falls Ihr Vorrat nicht bis Dienstag reicht, rufen Sie mich bitte an oder antworten Sie auf diese E-Mail. Dann suchen wir gemeinsam eine Lösung.

Vielen Dank für Ihr Verständnis.

Herzliche Grüße
Paul Engel
Rösterei Kornfeld

## R3

Überschrift: Noch keine Berichte gespeichert

Text: Klicken Sie in der Berichtsansicht auf „Speichern“, dann erscheint der Bericht in dieser Liste. Von hier aus können Sie ihn jederzeit wieder öffnen.

Schaltfläche: Berichtsansicht öffnen

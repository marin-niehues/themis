## R1

Der Build war nicht das Problem, der ist sauber durchgelaufen. Gescheitert ist der Health-Check nach dem Start, dreimal hintereinander mit Zeitüberschreitung.

Die Ursache: In der Produktionsumgebung fehlt die neue Umgebungsvariable `DATABASE_URL`. Ohne sie wartet der Dienst beim Start 30 Sekunden auf die Datenbank und bricht dann ab, deshalb kommt der Health-Check nie durch. In Staging ist die Variable gesetzt, darum lief es dort.

Geändert habe ich noch nichts. Sobald `DATABASE_URL` in Production gesetzt ist und das Deployment neu angestoßen wird, sollte es durchgehen. Soll ich das übernehmen?

## R2

Betreff: Ihre Espressobohnen kommen erst am Dienstag

Sehr geehrte Frau Brandt,

leider können wir Ihnen die bestellten 10 kg Espressobohnen nicht wie geplant am Freitag liefern. Unsere Röstmaschine muss repariert werden, deshalb kommt die Lieferung erst am Dienstag.

Es tut mir leid, dass Sie dadurch länger warten müssen. Als kleinen Ausgleich legen wir Ihrer Lieferung 1 kg Filterkaffee kostenlos bei.

Wenn Sie Fragen haben, erreichen Sie mich gern direkt.

Mit freundlichen Grüßen
Paul Engel
Rösterei Kornfeld

## R3

Überschrift: Noch keine gespeicherten Berichte

Text: Hier finden Sie Berichte, die Sie gespeichert haben. Öffnen Sie einen Bericht und klicken Sie in der Berichtsansicht auf „Speichern“.

Schaltfläche: Zu den Berichten

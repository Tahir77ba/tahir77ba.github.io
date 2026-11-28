# MR – Technik verbindet.

Persönliche digitale Visitenkarte · V0.5

Homepage: https://roethlisberger.cc/

## Kontaktdaten selbst ändern

1. Im Repository die Datei [contact.json](contact.json) öffnen.
2. Oben auf das Stiftsymbol (Edit this file) klicken.
3. Ausschliesslich die Werte zwischen den Anführungszeichen ändern. Feldnamen, Anführungszeichen, Kommas und Klammern stehen lassen.
4. Auf **Commit changes…** klicken und die Änderung im Branch **main** speichern.
5. Nach dem erfolgreichen GitHub-Pages-Deployment die Homepage neu laden (bei Bedarf Strg+F5). Auch die herunterladbare vCard enthält dann die aktuellen Daten.

| Feld | Bedeutung |
| --- | --- |
| firstName / lastName | Vor- und Nachname (beide erforderlich) |
| phone | Internationale Telefonnummer mit + und Landesvorwahl |
| email | Öffentliche E-Mail-Adresse |
| whatsapp | Internationale WhatsApp-Nummer mit + und Landesvorwahl |
| street / postalCode / city / country | Optionale öffentliche Adresse |
| website | HTTPS-Adresse der eigenen Homepage |
| linkedin | HTTPS-Adresse des LinkedIn-Profils |

Nicht gewünschte Angaben als leere Zeichenfolge "" belassen. Leere Kontaktfelder werden nicht angezeigt. Ungültige Telefon-, E-Mail- und URL-Formate werden ebenfalls ausgeblendet. Bei einer ungültigen oder nicht erreichbaren JSON-Datei zeigt die Homepage einen Hinweis statt fehlerhafter Kontaktdaten.

## Datenschutz und Sicherheit

Dieses Repository und die Homepage sind öffentlich. Nur Daten eintragen, die ausdrücklich zur öffentlichen Verbreitung bestimmt sind. Frühere Angaben können in der Git-Historie, Suchmaschinen oder Kopien erhalten bleiben. noindex ist kein Zugriffsschutz. Keine Passwörter, Tokens, privaten Dokumente oder internen Netzwerkadressen eintragen. Vor Veröffentlichung persönlicher Kontaktinformationen gültiges HTTPS prüfen. GitHub-Konto mit 2FA absichern.

Die Website ist statisch und unabhängig vom privaten Heimnetz. Die vCard wird lokal im Browser aus derselben JSON-Datei erzeugt. Bereits importierte Kontakte werden nicht automatisch aktualisiert. Externe Kontaktziele öffnen sich erst beim Anklicken.

## Dateien

- index.html: freigegebenes Design V0.4, Kontaktlogik V0.5
- contact.json: zentrale öffentliche Kontaktdaten
- CNAME: Zuordnung der Domain; nicht verändern
- README.md: diese Anleitung

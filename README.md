# WerkSpot

WerkSpot ist eine webbasierte Anwendung zur Parkplatzsuche und Navigation für Handwerksbetriebe in der Stadt Bern. Die Anwendung wurde im Rahmen eines Studienprojekts an der Berner Fachhochschule entwickelt.

## Projektbeschreibung

WerkSpot unterstützt Handwerkerinnen und Handwerker dabei, Parkmöglichkeiten in der Nähe ihres Einsatzortes zu finden. Dazu kann eine Zieladresse eingegeben werden. Anschliessend zeigt die Anwendung erfasste Parkflächen in einem Umkreis von bis zu 500 Metern an.

## Funktionen

- Adresssuche in der Stadt Bern
- Anzeige realer Parkplatzstandorte
- Interaktive Kartenansicht
- Filterung nach Entfernung
- Integrierte GPS-Navigation mit Routenberechnung
- Speicherung von Favoriten
- Parkzeit-Timer mit Erinnerungsfunktion
- Unterstützung von fünf Sprachen: Deutsch, Französisch, Italienisch, Rätoromanisch und Englisch
- Responsive Darstellung für Smartphone und Desktop

## Verwendete Technologien

- HTML, CSS und JavaScript
- Leaflet und OpenStreetMap für die Kartendarstellung
- GeoAdmin-API für die Adresssuche
- OSRM für die Routenberechnung
- Geoportal Stadt Bern als Quelle der Parkplatzdaten
- LocalStorage zur lokalen Speicherung von Informationen
- GitHub für die Versionsverwaltung
- Vercel für das Hosting

## Datenquellen und Einschränkungen

Die verwendeten Parkplatzdaten stammen aus dem Geoportal der Stadt Bern und wurden als lokale JSON-Datei integriert.

WerkSpot verfügt derzeit über keine Live-Belegungsdaten. Angezeigte Parkflächen sind deshalb nicht automatisch verfügbar. Die geltenden Parkregeln und die Beschilderung müssen vor Ort überprüft werden.

## Projektlinks

Web-App: https://werk-spot-five.vercel.app/

GitHub-Repository: https://github.com/prithish10/WerkSpot

## Technische Dokumentation

Im Produktbericht werden die Systemarchitektur, die verwendeten Datenquellen, externe Schnittstellen sowie das Datenmodell beschrieben. Dazu wurden ein UML-Komponentendiagramm und ein ER-Diagramm erstellt.

## Projektkontext

WerkSpot wurde im Rahmen des Moduls BCS an der Berner Fachhochschule entwickelt.

Der Prototyp dient als Proof of Concept und demonstriert die technische Machbarkeit der Parkplatzsuche und Navigation.

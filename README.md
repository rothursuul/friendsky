# Friendsky

Private Gruppen, Events und verschlüsselter Chat auf dem AT Protocol, dem offenen Netzwerk hinter Bluesky.

Friendsky ist in der Konzeptphase. Es gibt einen klickbaren Design-Prototyp für iOS und eine Architektur. Programmiert wird im Förderzeitraum, für den wir uns beim Prototype Fund bewerben.

## Was wir bauen

- **Einen Verschlüsselungslayer für das AT Protocol** als Open-Source-Baustein: ein Kern in Rust, der mit OpenMLS (IETF-Standard MLS) verschlüsselt und über atrium mit dem AT Protocol spricht, inklusive OAuth-Anmeldung und Spaces. Über UniFFI ist er an Swift und Kotlin angebunden. Damit können auch andere Apps im AT Protocol verschlüsselte Gruppen anbieten.
- **Die App Friendsky** für iOS (SwiftUI) und Android (Jetpack Compose) als erste Anwendung darauf.
- **Friendsky-PDS und Friendsky-Dienst** (Node.js, Postgres, als Docker-Image selbst hostbar). Auf den PDS liegen neue Konten sowie Gruppen und Events mit ihren Spaces. Der Dienst verwaltet Mitglieder und Rollen und stellt Nachrichten zu.
## Screens

Design-Prototyp, Stand November 2026.

<table>
  <tr>
    <td align="center" valign="top"><img src="assets/screens/01-willkommen.jpg" alt="Screen: Willkommen" width="180"><br><sub>Willkommen</sub></td>
    <td align="center" valign="top"><img src="assets/screens/02-chats.jpg" alt="Screen: Chats" width="180"><br><sub>Chats</sub></td>
    <td align="center" valign="top"><img src="assets/screens/03-verschluesselter-chat.jpg" alt="Screen: Verschlüsselter Chat" width="180"><br><sub>Verschlüsselter Chat</sub></td>
    <td align="center" valign="top"><img src="assets/screens/04-gruppen.jpg" alt="Screen: Gruppen" width="180"><br><sub>Gruppen</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screens/05-gruppen-privat.jpg" alt="Screen: Gruppen, privat" width="180"><br><sub>Gruppen, privat</sub></td>
    <td align="center" valign="top"><img src="assets/screens/06-gruppen-oeffentlich.jpg" alt="Screen: Gruppen, öffentlich" width="180"><br><sub>Gruppen, öffentlich</sub></td>
    <td align="center" valign="top"><img src="assets/screens/07-gruppe.jpg" alt="Screen: Gruppe" width="180"><br><sub>Gruppe</sub></td>
    <td align="center" valign="top"><img src="assets/screens/08-gelistete-gruppe.jpg" alt="Screen: Gelistete Gruppe von außen" width="180"><br><sub>Gelistete Gruppe von außen</sub></td>
  </tr>
  <tr>
    <td align="center" valign="top"><img src="assets/screens/09-neue-gruppe.jpg" alt="Screen: Neue Gruppe" width="180"><br><sub>Neue Gruppe</sub></td>
    <td align="center" valign="top"><img src="assets/screens/10-events.jpg" alt="Screen: Events" width="180"><br><sub>Events</sub></td>
    <td align="center" valign="top"><img src="assets/screens/11-event.jpg" alt="Screen: Event" width="180"><br><sub>Event</sub></td>
  </tr>
</table>

## Architektur

Beispiel: Alice ist Admin und fügt Bob hinzu.

<img src="assets/architektur.png" alt="Architekturdiagramm mit vier Spalten: Geräte (App von Alice als Admin, App von Bob als Mitglied), Friendsky-Dienst mit Mitgliederdienst, Delivery Service und Push-Versand, PDS (Konto von Alice auf bsky.social, Konto der Gruppe und Konto von Bob auf dem Friendsky-PDS) und Netz (anderer Server, PLC Directory, Wer sieht was). Die Schritte 1 bis 9 stehen in der Liste darunter." width="100%">

1. Alice meldet sich an. Ihre App legt Schlüsselpakete in einen Space ihres Kontos oder, ohne Spaces, beim Dienst ab.
2. Bob legt ein neues Friendsky-Konto an. Es liegt auf dem Friendsky-PDS und funktioniert auch in Bluesky.
3. Alice fügt Bob hinzu: Ihre App schickt eine von ihr signierte MLS-Änderung an den Dienst, der sie prüft.
4. Bobs App holt einen Token von seinem PDS. Der Friendsky-PDS fragt den Dienst und gibt den Space-Zugang aus.
5. Der Dienst prüft Signatur und Rolle, ordnet Änderungen und Nachrichten und schreibt sie in den Space.
6. Bob bekommt einen Push ohne Klartext. Den Inhalt sieht er in der Mitteilung erst, wenn er sein Handy entsperrt.
7. Alle Beiträge sind Chatnachrichten, auch Umfragen und Events, verschlüsselt im Space der Gruppe.
8. Das PLC Directory löst did:plc:gruppe auf und nennt Server und Schlüssel der Gruppe.
9. Umzug: Wer einen Rotationsschlüssel hält, leitet die DID um. Die Daten des Space kommen aus einer Sicherung.

Alle Gruppen und Events liegen zusammen auf einem zweiten Friendsky-PDS, getrennt von den Konten der Personen.

### Ebene 1: öffentlich unsichtbar, wer in welcher Gruppe ist

Die Buchstaben A bis E im Diagramm zeigen, wo die Maßnahmen greifen.

- **A:** Gruppen-DIDs haben ein zufälliges Handle und je einen neuen Rotationsschlüssel.
- **B:** Inhalte und Mitgliedschaften liegen nur im Space, nicht im öffentlichen Datenstrom.
- **C:** Keine Beitrittsposts, keine öffentlichen Datensätze über Mitgliedschaften.
- **D:** Änderungen an der Gruppe sind signiert und nur für Mitglieder und den Dienst lesbar.
- **E:** Öffentlich liegen nur Identitätsschlüssel und ein Reservepaket.

### Schlüssel

Schlüssel, die Nachrichten öffnen, gibt es nur auf den Geräten.

| Schlüssel | Privater Teil liegt | Wofür |
|---|---|---|
| Identitätsschlüssel | Auf den Geräten der Person und im verschlüsselten Backup | Bestätigt jedes Gerät der Person. Daraus entsteht die Sicherheitsnummer. |
| MLS-Geräteschlüssel | Nur auf dem Gerät | Unterschreibt Nachrichten und Änderungen und empfängt neue Gruppenschlüssel. |
| Gruppen- und Nachrichtenschlüssel | Nur auf den Geräten der Mitglieder, mit jeder Änderung neu | Verschlüsselt alle Inhalte, auch Umfragen und Zusagen. |
| Orga-Schlüssel öffentlicher Events | Auf den Geräten der Veranstalter:innen | Verschlüsselt private Zusagen zu öffentlichen Events. |
| Signaturschlüssel eines Kontos | Beim PDS des Kontos | Unterschreibt öffentliche Datensätze, Anmeldungen und bei Gruppen die Space-Zugänge. |
| Rotationsschlüssel der Gruppen-DID | Gründerin, Friendsky-Dienst, Friendsky-PDS | Umzug der Gruppe. Wer die Leitung abgibt, gibt Rang 1 weiter. |
| Backup | Wiederherstellungsschlüssel nur bei der Person | Verlauf, Gruppenliste und Identitätsschlüssel. Keine MLS-Schlüssel. |

### Events

- Private Events bekommen eine eigene DID und einen eigenen Space, wie eine Gruppe.
- Öffentliche und ungelistete Events nutzen das Format von Smoke Signal.
- Private Zusagen sind mit dem Orga-Schlüssel verschlüsselt. Die Zahl steht in einem eigenen Zusatzdatensatz neben dem Event.

## Team

Per Gülzow und Julian Hesse.

## Lizenz

Alles wird Open Source veröffentlicht. Die Lizenz legen wir mit dem ersten Code fest.



# **IPERKA-Dokumentation – hoop2work**

---

## I – **Informieren**

### Projektkontext

Das Ziel des Projekts *hoop2work* ist es, eine Business-Trip-Planungsapplikation zu entwickeln. Die Anwendung besteht aus einem **Frontend (Next.js)** und einem **Backend (Spring Boot, Java, MySQL, Docker)**.

Benutzer können sich Trips und Meetingräume anschauen, ohne eingeloggt zu sein. Nach der Registrierung/Login wird die Benutzeroberfläche erweitert: Teams können erstellt, Benutzer verwaltet, Budgets zugewiesen und Trips samt Meetingräumen gebucht werden.

### Technischer Überblick

* **Frontend:** Next.js
* **Backend:** Spring Boot (Java), MySQL, Docker
* **Zugänglichkeit:** Lokale Entwicklungsumgebung
* **Teamverwaltung:** Jeder Benutzer kann ein Team gründen. Ein Teammanager kann Mitglieder hinzufügen/entfernen.
* **Budget:** Vordefiniert für jedes Team (zeitbedingt nicht umsetzbar)
* **Meetingräume & Trips:** Ein Trip kann beliebig viele Meetingräume enthalten, solange kein Raum mehrfach am selben Datum verwendet wird.

---

## P – **Planen**

### Aufgabenverteilung

* **Frontend:** Hauptsächlich von Luc, unterstützt durch Timo
* **Backend:** Vollständig von Timo umgesetzt

### Zeitplanung

* Geplante Arbeitszeit: 24 Lektionen
* Aufbau nach Feature-Blöcken: zuerst grundlegende Funktionen, dann erweiterte Features
* Eine Reservephase wurde gegen Ende eingeplant

### Herausforderungen (Erwartet)

* Unerfahrenheit mit Docker

---

## E – **Entscheiden**

### Technologieentscheidungen

| Bereich               | Entscheidung       | Begründung                                                 |
| --------------------- | ------------------ | ---------------------------------------------------------- |
| **Backend**           | Spring Boot        | Vorgegeben vom Projektauftrag                              |
| **Frontend**          | Next.js            | Erfahrung aus vorherigen dem Geschäft                      |
| **Datenbank**         | MySQL + phpMyAdmin | Vertrautheit mit der Umgebung                              |
| **Containerisierung** | Docker             | Keine Alternativen bekannt, einfache lokale Bereitstellung |
| **Kommunikation**     | REST API           | Einfachheit, Standard bei Webanwendungen                   |

### Rechteverwaltung

Im Team gibt es einen Projektmanager, der Verwaltungsrechte (z.B. Nutzer hinzufügen) besitzt.

---

## R – **Realisieren**

### Technischer Aufbau

* Zwei separate Repositories (Frontend & Backend) innerhalb einer GitHub-Organisation
* Backend in Docker gehostet

### Feature-Umsetzung (chronologisch)

**Backend:**

1. User-Service
2. Team-Service
3. Trip-Service
4. MeetingRoom-Service

**Frontend:**

1. UI-Templates
2. Anbindung an API

### REST-Endpunkte

### UserController (`/auth`)

| HTTP-Methode | Pfad             | Beschreibung                            |
| ------------ | ---------------- | --------------------------------------- |
| POST         | `/auth/login`    | Benutzer-Login                          |
| POST         | `/auth/register` | Benutzerregistrierung                   |
| GET          | `/auth/me`       | Aktuellen Benutzer abrufen (über Token) |
| GET          | `/auth/users`    | Alle Benutzer abrufen                   |

---

### TeamController (`/api/teams`)

| HTTP-Methode | Pfad                                 | Beschreibung                   |
| ------------ | ------------------------------------ | ------------------------------ |
| GET          | `/api/teams`                         | Alle Teams abrufen             |
| GET          | `/api/teams/{id}`                    | Einzelnes Team per ID          |
| GET          | `/api/teams/user/{userId}`           | Teams eines Benutzers          |
| GET          | `/api/teams/{teamId}/users`          | Benutzer eines Teams           |
| GET          | `/api/teams/{id}/members`            | Mitglieder eines Teams abrufen |
| POST         | `/api/teams/{teamId}/users/{userId}` | Benutzer zu Team hinzufügen    |
| DELETE       | `/api/teams/{teamId}/users/{userId}` | Benutzer aus Team entfernen    |

---

### TripController (`/api/trips`)

#### PredefinedTrip

| HTTP-Methode | Pfad                         | Beschreibung                       |
| ------------ | ---------------------------- | ---------------------------------- |
| GET          | `/api/trips/predefined`      | Alle vordefinierten Trips abrufen  |
| GET          | `/api/trips/predefined/{id}` | Vordefinierten Trip per ID abrufen |
| GET          | `/api/trips`                 | Alias: Alle vordefinierten Trips   |

#### TripInstance

| HTTP-Methode | Pfad                                 | Beschreibung                           |
| ------------ | ------------------------------------ | -------------------------------------- |
| POST         | `/api/trips/instances`               | Neue TripInstance erstellen            |
| GET          | `/api/trips/instances/team/{teamId}` | Alle Trips für ein Team                |
| GET          | `/api/trips/instances/user/{userId}` | Alle Trips für einen Benutzer          |
| GET          | `/api/trips/instances/{id}`          | TripInstance per ID abrufen            |
| PATCH        | `/api/trips/instances/{id}`          | TripInstance-Daten ändern (Start/Ende) |

#### TripInstanceUser

| HTTP-Methode | Pfad                                           | Beschreibung                   |
| ------------ | ---------------------------------------------- | ------------------------------ |
| POST         | `/api/trips/instances/{tripId}/users/{userId}` | Benutzer zu Trip hinzufügen    |
| DELETE       | `/api/trips/instances/{tripId}/users/{userId}` | Benutzer aus Trip entfernen    |
| GET          | `/api/trips/instances/{tripId}/users`          | Benutzerliste für Trip abrufen |

---

### MeetingRoomController (`/api/meeting-room-instances`)

| HTTP-Methode | Pfad                                           | Beschreibung                                   |
| ------------ | ---------------------------------------------- | ---------------------------------------------- |
| POST         | `/api/meeting-room-instances`                  | Neue MeetingRoomInstance erstellen             |
| PATCH        | `/api/meeting-room-instances/{id}`             | Buchungszeiten ändern                          |
| GET          | `/api/meeting-room-instances/{id}`             | MeetingRoomInstance per ID abrufen             |
| GET          | `/api/meeting-room-instances/by-trip/{tripId}` | Alle MeetingRoomInstances für Trip abrufen     |
| GET          | `/api/meeting-room-instances/predefined`       | Liste aller vordefinierten Meetingräume        |
| GET          | `/api/meetingrooms`                            | Alias: Liste aller vordefinierten Meetingräume |
| DELETE       | `/api/meeting-room-instances/{id}`             | MeetingRoomInstance löschen                    |

* Datenkommunikation über JSON & API-Calls
* Einladungen: Mitglieder werden direkt via Benutzername hinzugefügt 

---

## K – **Kontrollieren**

### Testing & Qualität

* Manuelle Tests mit **Insomnia**
* Fehlerfälle durch API-Responses mit Fehlermeldungen behandelt
* Validierung auf **Frontend- und Backend-Ebene**
* Passwörter werden gehashed gespeichert

### Sicherheits- und Qualitätsaspekte

* Keine externe Logging/Monitoring-Lösung implementiert
* Keine rollenbasierte Zugriffskontrolle außer Teammanager
* Fehler-Handling rudimentär, aber funktional

---

## A – **Auswerten**

### Erfolgreich umgesetzt

* Booking-System für Trips und Meetingräume
* Team-Erstellung mit Member-Management 
* User-Authentifizierung inkl. Passwort-Hashing
* Grundlegendes UI

### Noch offen / fehlende Zeit zum umsetzen

* Team-Funktionen (vollständiges Management)
* Benutzer-Einstellungen
* Verbesserte Validierung im Backend
* Fertigstellung und Polishing des Frontends

### Learnings / Verbesserungspotenzial

* Zeitmanagement verbessern
* Featureplanung strukturierter durchführen
* Früher mit Containerisierung vertraut machen

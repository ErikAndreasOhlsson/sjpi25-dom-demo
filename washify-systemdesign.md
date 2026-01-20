# OOAD Inlämningsuppgift - Washify
## Examensarbete SJPI24
**Student:** Jan Elia  
**Klass:** SJPI24  
**Projekt:** Washify – A Next.js-Based On-Site Car Wash Booking System  
**Datum:** 2026-01-08

---

## Innehållsförteckning
1. [Requirements](#1-requirements)
2. [Use Cases](#2-use-cases)
3. [Epics & User Stories](#3-epics--user-stories)
4. [UML-diagram](#4-uml-diagram)
   - Use Case Diagram
   - Class Diagram
   - Sequence Diagram
   - Activity Diagram
   - ER Diagram

---

## 1. Requirements

### 1.1 Funktionella krav

#### Kundfunktionalitet
- **REQ-001:** Systemet ska tillåta kunder att välja mellan olika tvättpaket (Basic, Premium, Deluxe)
- **REQ-002:** Systemet ska tillåta kunder att ange adress för mobil biltvätt
- **REQ-003:** Systemet ska tillåta kunder att välja önskat datum och tid för bokning
- **REQ-004:** Systemet ska validera att vald tid är tillgänglig
- **REQ-005:** Systemet ska samla in kundinformation (namn, e-post, telefon, bilmodell)
- **REQ-006:** Systemet ska skicka bokningsbekräftelse via e-post till kund
- **REQ-007:** Systemet ska generera unikt bokningsnummer för varje bokning
- **REQ-008:** Systemet ska tillåta kunder att se sina aktiva bokningar
- **REQ-009:** Systemet ska visa priser för olika tvättpaket

#### Adminfunktionalitet
- **REQ-010:** Systemet ska kräva autentisering för administratörer
- **REQ-011:** Systemet ska visa alla inkomna bokningar i en dashboard
- **REQ-012:** Systemet ska tillåta admin att filtrera bokningar efter datum och status
- **REQ-013:** Systemet ska tillåta admin att uppdatera bokningsstatus (Pending, Confirmed, Completed, Cancelled)
- **REQ-014:** Systemet ska tillåta admin att se kundinformation för varje bokning
- **REQ-015:** Systemet ska logga alla statusändringar med tidsstämpel

#### Systemfunktionalitet
- **REQ-016:** Systemet ska lagra all bokningsdata i databas
- **REQ-017:** Systemet ska validera formulärdata både client-side och server-side
- **REQ-018:** Systemet ska hantera felmeddelanden användarvänligt
- **REQ-019:** Systemet ska vara responsivt för mobil, surfplatta och desktop

### 1.2 Icke-funktionella krav

#### Prestanda
- **NFR-001:** Bokningsformuläret ska laddas inom 2 sekunder
- **NFR-002:** API-responses ska vara under 500ms för normala queries
- **NFR-003:** E-postbekräftelser ska skickas inom 30 sekunder efter bokning

#### Säkerhet
- **NFR-004:** Admin-gränssnitt ska kräva säker autentisering
- **NFR-005:** Känslig data ska krypteras i databasen
- **NFR-006:** API-endpoints ska ha rate limiting
- **NFR-007:** Formulär ska skyddas mot CSRF och XSS-attacker

#### Användbarhet
- **NFR-008:** Bokningsprocessen ska kunna genomföras på max 3 minuter
- **NFR-009:** Gränssnittet ska följa WCAG 2.1 AA-standarder för tillgänglighet
- **NFR-010:** Felmeddelanden ska vara tydliga och hjälpsamma

#### Skalbarhet
- **NFR-011:** Systemet ska kunna hantera minst 100 samtidiga användare
- **NFR-012:** Databasen ska kunna lagra minst 10,000 bokningar utan prestandaförlust

#### Underhållbarhet
- **NFR-013:** Koden ska följa Next.js best practices
- **NFR-014:** All kod ska vara dokumenterad med kommentarer
- **NFR-015:** Projektet ska ha minst 70% testtäckning

---

## 2. Use Cases

### Use Case 1: Boka biltvätt

**ID:** UC-001  
**Namn:** Boka biltvätt  
**Aktör:** Kund  
**Beskrivning:** Kund bokar en mobil biltvättstjänst på önskad plats och tid  
**Förutsättningar:** Kund har tillgång till webbplatsen  
**Eftervillkor:** Bokning är skapad och bekräftelse skickad till kund

**Huvudflöde:**
1. Kund navigerar till bokningssidan
2. Systemet visar tillgängliga tvättpaket med priser
3. Kund väljer önskat tvättpaket
4. Systemet visar formulär för bokningsdetaljer
5. Kund anger adress för biltvätten
6. Kund väljer datum från kalender
7. Systemet visar tillgängliga tider för valt datum
8. Kund väljer önskad tid
9. Kund fyller i personuppgifter (namn, e-post, telefon)
10. Kund anger bilmodell och registreringsnummer
11. Kund granskar bokningssammanfattning
12. Kund bekräftar bokning
13. Systemet validerar all inmatad data
14. Systemet sparar bokningen i databasen
15. Systemet genererar unikt bokningsnummer
16. Systemet skickar bekräftelsemail till kund
17. Systemet visar bekräftelsesida med bokningsnummer

**Alternativa flöden:**

**A1: Vald tid är inte tillgänglig (efter steg 8)**
- 8a. Systemet visar felmeddelande att tiden är bokad
- 8b. Systemet föreslår närmaste tillgängliga tider
- 8c. Återgå till steg 7

**A2: Valideringsfel i formulär (efter steg 13)**
- 13a. Systemet identifierar felaktig data
- 13b. Systemet visar specifika felmeddelanden vid relevanta fält
- 13c. Återgå till steg 9

**A3: E-post kan inte skickas (efter steg 16)**
- 16a. Systemet loggar felet
- 16b. Systemet visar varning till kund
- 16c. Bokningen sparas ändå
- 16d. Fortsätt till steg 17

---

### Use Case 2: Visa bokningar (Admin)

**ID:** UC-002  
**Namn:** Visa bokningar  
**Aktör:** Admin  
**Beskrivning:** Admin ser och hanterar inkomna bokningar  
**Förutsättningar:** Admin är inloggad i systemet  
**Eftervillkor:** Admin har översikt över bokningar

**Huvudflöde:**
1. Admin navigerar till dashboard
2. Systemet hämtar alla bokningar från databasen
3. Systemet visar bokningar i tabellformat
4. Admin kan se bokningsnummer, kund, datum, tid, status och tjänst
5. Admin kan sortera efter valfri kolumn
6. Admin kan filtrera efter datum-intervall
7. Admin kan filtrera efter status
8. Systemet uppdaterar visningen baserat på filter

**Alternativa flöden:**

**A1: Inga bokningar finns (efter steg 2)**
- 2a. Systemet visar meddelande "Inga bokningar ännu"
- 2b. Avsluta

---

### Use Case 3: Uppdatera bokningsstatus

**ID:** UC-003  
**Namn:** Uppdatera bokningsstatus  
**Aktör:** Admin  
**Beskrivning:** Admin ändrar status på en bokning  
**Förutsättningar:** Admin är inloggad och visar bokningar  
**Eftervillkor:** Bokningsstatus är uppdaterad

**Huvudflöde:**
1. Admin väljer en bokning från listan
2. Systemet visar bokningsdetaljer
3. Admin klickar på "Ändra status"
4. Systemet visar dropdown med statusval (Pending, Confirmed, Completed, Cancelled)
5. Admin väljer ny status
6. Admin bekräftar ändringen
7. Systemet validerar statusändringen
8. Systemet uppdaterar status i databasen
9. Systemet loggar ändringen med tidsstämpel och admin-id
10. Systemet visar bekräftelse
11. Systemet uppdaterar bokningslistan

**Alternativa flöden:**

**A1: Ogiltig statusändring (efter steg 7)**
- 7a. Systemet visar felmeddelande om ogiltig övergång
- 7b. Återgå till steg 4

---

### Use Case 4: Logga in (Admin)

**ID:** UC-004  
**Namn:** Admin-inloggning  
**Aktör:** Admin  
**Beskrivning:** Admin loggar in i systemet  
**Förutsättningar:** Admin har giltigt konto  
**Eftervillkor:** Admin är autentiserad och kan nå admin-funktioner

**Huvudflöde:**
1. Admin navigerar till inloggningssidan
2. Systemet visar inloggningsformulär
3. Admin anger e-postadress
4. Admin anger lösenord
5. Admin klickar på "Logga in"
6. Systemet validerar credentials
7. Systemet skapar session
8. Systemet redirectar till dashboard

**Alternativa flöden:**

**A1: Felaktiga credentials (efter steg 6)**
- 6a. Systemet visar felmeddelande "Fel e-post eller lösenord"
- 6b. Systemet loggar misslyckad inloggning
- 6c. Återgå till steg 2

**A2: För många misslyckade försök**
- 6d. Systemet blockerar kontot temporärt (15 minuter)
- 6e. Systemet visar meddelande om blockering
- 6f. Avsluta

---

### Use Case 5: Se bokningsdetaljer

**ID:** UC-005  
**Namn:** Se bokningsdetaljer  
**Aktör:** Kund  
**Beskrivning:** Kund ser sina aktiva bokningar  
**Förutsättningar:** Kund har gjort minst en bokning  
**Eftervillkor:** Kund har sett bokningsinformation

**Huvudflöde:**
1. Kund navigerar till "Mina bokningar"
2. Systemet visar formulär för att ange bokningsnummer eller e-post
3. Kund anger bokningsnummer (eller e-post)
4. Systemet söker efter matchande bokningar
5. Systemet visar bokningsdetaljer (datum, tid, adress, status, tvättpaket)
6. Kund kan se aktuell status

**Alternativa flöden:**

**A1: Ingen bokning hittas (efter steg 4)**
- 4a. Systemet visar meddelande "Ingen bokning hittades"
- 4b. Återgå till steg 2

---

## 3. Epics & User Stories

### Epic 1: Kundbokningssystem

**Beskrivning:** Kunder ska kunna boka mobil biltvätt via en användarvänlig webbplats

#### User Stories:

**US-1.1: Välja tvättpaket**
- **Som** kund
- **Vill jag** se olika tvättpaket med priser och inkluderade tjänster
- **Så att** jag kan välja det paket som passar mina behov
- **Acceptanskriterier:**
  - Minst 3 olika paket visas (Basic, Premium, Deluxe)
  - Varje paket visar pris och inkluderade tjänster
  - Ett paket kan väljas genom klick
  - Valt paket markeras visuellt

**US-1.2: Ange bokningsdetaljer**
- **Som** kund
- **Vill jag** kunna ange när och var jag vill ha biltvätten
- **Så att** tjänsten utförs på rätt plats och tid
- **Acceptanskriterier:**
  - Adressfält med validering
  - Datumväljare som endast visar framtida datum
  - Tidsval baserat på tillgänglighet
  - Alla fält valideras innan vidare

**US-1.3: Ange personuppgifter**
- **Som** kund
- **Vill jag** kunna lämna mina kontaktuppgifter
- **Så att** företaget kan nå mig vid behov
- **Acceptanskriterier:**
  - Fält för namn, e-post, telefon
  - E-postvalidering (format)
  - Telefonvalidering (svenskt format)
  - Fält för bilmodell och registreringsnummer

**US-1.4: Få bokningsbekräftelse**
- **Som** kund
- **Vill jag** få bekräftelse på min bokning via e-post
- **Så att** jag har dokumentation och detaljer
- **Acceptanskriterier:**
  - E-post skickas inom 30 sekunder
  - E-post innehåller bokningsnummer, datum, tid, adress, pris
  - Bekräftelsesida visas efter bokning
  - Bokningsnummer visas tydligt

**US-1.5: Se mina bokningar**
- **Som** kund
- **Vill jag** kunna se mina aktiva bokningar
- **Så att** jag kan hålla koll på planerade tvättar
- **Acceptanskriterier:**
  - Sök via bokningsnummer eller e-post
  - Visar alla matchande bokningar
  - Status och bokningsdetaljer visas

---

### Epic 2: Admin-hanteringssystem

**Beskrivning:** Administratörer ska kunna hantera inkomna bokningar effektivt

#### User Stories:

**US-2.1: Logga in säkert**
- **Som** admin
- **Vill jag** logga in med e-post och lösenord
- **Så att** endast behöriga kan nå admin-funktioner
- **Acceptanskriterier:**
  - Inloggningsformulär med validering
  - Session skapas vid lyckad inloggning
  - Felmeddelande vid fel credentials
  - Rate limiting vid upprepade misslyckade försök

**US-2.2: Se alla bokningar**
- **Som** admin
- **Vill jag** se en översikt över alla bokningar
- **Så att** jag kan planera arbetsdagen
- **Acceptanskriterier:**
  - Dashboard visar alla bokningar i tabell
  - Varje rad visar: datum, tid, kund, status, tjänst
  - Bokningar sorteras efter datum (närmast först)
  - Bokningsnummer är klickbart för detaljer

**US-2.3: Filtrera bokningar**
- **Som** admin
- **Vill jag** kunna filtrera bokningar efter datum och status
- **Så att** jag lätt hittar relevanta bokningar
- **Acceptanskriterier:**
  - Datumfilter (från-till)
  - Statusfilter (dropdown)
  - Filter kan kombineras
  - "Rensa filter"-knapp
  - Filtrering uppdaterar listan direkt

**US-2.4: Uppdatera bokningsstatus**
- **Som** admin
- **Vill jag** kunna ändra status på bokningar
- **Så att** korrekt status visas för varje bokning
- **Acceptanskriterier:**
  - Dropdown med statusval
  - Bekräftelsedialog innan ändring
  - Status uppdateras i realtid
  - Ändringshistorik loggas

**US-2.5: Se bokningsdetaljer**
- **Som** admin
- **Vill jag** se fullständig information om en bokning
- **Så att** jag vet exakt vad som ska utföras
- **Acceptanskriterier:**
  - Modal/sida med all bokningsinfo
  - Kundinformation (namn, e-post, telefon)
  - Biluppgifter (modell, registreringsnummer)
  - Adress visas tydligt

---

### Epic 3: Systemintegration och säkerhet

**Beskrivning:** Systemet ska vara säkert, pålitligt och integrerat

#### User Stories:

**US-3.1: Validera formulärdata**
- **Som** systemet
- **Vill jag** validera all inmatad data
- **Så att** endast giltig data sparas
- **Acceptanskriterier:**
  - Client-side validering för omedelbar feedback
  - Server-side validering för säkerhet
  - Tydliga felmeddelanden på svenska
  - Highlighta fält med fel

**US-3.2: Hantera databasoperationer**
- **Som** systemet
- **Vill jag** säkert lagra och hämta data från databas
- **Så att** ingen data förloras
- **Acceptanskriterier:**
  - CRUD-operationer för bokningar
  - Transaktioner för dataintegritet
  - Felhantering vid databasfel
  - Connection pooling för prestanda

**US-3.3: Skicka e-postmeddelanden**
- **Som** systemet
- **Vill jag** skicka bekräftelsemejl till kunder
- **Så att** de får dokumentation på sina bokningar
- **Acceptanskriterier:**
  - Integration med e-posttjänst (Resend/SendGrid)
  - HTML-formaterat e-postmeddelande
  - Logga alla skickade e-postmeddelanden

**US-3.4: Skydda admin-endpoints**
- **Som** systemet
- **Vill jag** skydda admin-funktioner
- **Så att** endast autentiserade admins har åtkomst
- **Acceptanskriterier:**
  - Middleware för autentiseringskontroll
  - Sessions med timeout
  - CSRF-protection
  - Rate limiting på API-endpoints

---

### Epic 4: Användarupplevelse och Design

**Beskrivning:** Plattformen ska vara användarvänlig och responsiv

#### User Stories:

**US-4.1: Responsiv design**
- **Som** användare
- **Vill jag** kunna använda sidan på alla enheter
- **Så att** jag kan boka var jag än är
- **Acceptanskriterier:**
  - Fungerar på mobil, surfplatta och desktop
  - Touch-vänliga knappar och kontrolls
  - Läsbar text utan zoom
  - Anpassade layouter per skärmstorlek

**US-4.2: Tydlig navigering**
- **Som** användare
- **Vill jag** enkelt hitta det jag söker
- **Så att** jag snabbt kan genomföra min uppgift
- **Acceptanskriterier:**
  - Tydlig navigationsmeny
  - Breadcrumbs för orientering
  - "Tillbaka"-knappar där relevant
  - Konsekvent layout

**US-4.3: Snabb laddningstid**
- **Som** användare
- **Vill jag** att sidan laddar snabbt
- **Så att** jag inte behöver vänta
- **Acceptanskriterier:**
  - Initial load under 2 sekunder
  - Optimerade bilder
  - Lazy loading för innehåll nedanför fold
  - Loading indicators för async-operationer

**US-4.4: Tillgänglig för alla**
- **Som** användare med funktionsnedsättning
- **Vill jag** kunna använda sidan
- **Så att** jag inte exkluderas
- **Acceptanskriterier:**
  - Semantic HTML
  - ARIA-labels där behövs
  - Keyboard navigation fungerar
  - Tillräcklig färgkontrast

---

## 4. UML-diagram

### 4.1 Use Case Diagram

```mermaid
%%{init: {'theme':'base'}}%%
graph LR
    subgraph Washify["Washify Bokningssystem"]
        direction TB
        UC1((Boka<br/>biltvätt))
        UC2((Se<br/>boknings-<br/>detaljer))
        UC3((Logga in))
        UC4((Visa alla<br/>bokningar))
        UC5((Uppdatera<br/>boknings-<br/>status))
        UC6((Filtrera<br/>bokningar))
        UC7((Se full<br/>boknings-<br/>info))
        UC8((Skicka<br/>bekräftelse-<br/>email))
    end
    
    Kund([👤 Kund])
    Admin([👤 Admin])
    Email([📧 E-postsystem])
    
    Kund ---|associeras med| UC1
    Kund ---|associeras med| UC2
    
    Admin ---|associeras med| UC3
    Admin ---|associeras med| UC4
    Admin ---|associeras med| UC5
    Admin ---|associeras med| UC6
    Admin ---|associeras med| UC7
    
    UC1 -.-|extends| UC8
    UC8 ---|använder| Email
    
    UC4 -.-|includes| UC3
    UC5 -.-|includes| UC3
    UC6 -.-|includes| UC3
    UC7 -.-|includes| UC3
```

**Beskrivning:**
- **Aktörer:**
  - **Kund:** Slutanvändare som bokar biltvättstjänster
  - **Admin:** Administratör som hanterar bokningar
  - **E-postsystem:** Externt system för e-postutskick

- **Use Cases:**
  - **Kund:** Kan boka biltvätt och se sina bokningsdetaljer
  - **Admin:** Kan logga in, visa, filtrera och uppdatera bokningar
  - **Include-relationer:** Flera admin-funktioner kräver inloggning
  - **Extend-relationer:** Bokning triggar automatisk e-postbekräftelse

---

### 4.2 Class Diagram

```mermaid
classDiagram
    class Booking {
        -String id
        -String bookingNumber
        -Date bookingDate
        -Time bookingTime
        -String address
        -BookingStatus status
        -Date createdAt
        -Date updatedAt
        +createBooking()
        +updateStatus(newStatus)
        +getBookingDetails()
        +cancelBooking()
    }
    
    class Customer {
        -String id
        -String name
        -String email
        -String phone
        -String carModel
        -String licensePlate
        +createCustomer()
        +updateCustomer()
        +getCustomerBookings()
        +validateEmail()
        +validatePhone()
    }
    
    class ServicePackage {
        -String id
        -String name
        -String description
        -Number price
        -String[] includedServices
        -Number duration
        +getPackageDetails()
        +calculatePrice()
        +isAvailable()
    }
    
    class Admin {
        -String id
        -String email
        -String passwordHash
        -String role
        -Date lastLogin
        +login(email, password)
        +logout()
        +changePassword(newPassword)
        +isAuthenticated()
    }
    
    class BookingStatusLog {
        -String id
        -BookingStatus oldStatus
        -BookingStatus newStatus
        -Date timestamp
        -String adminId
        -String notes
        +logStatusChange()
        +getStatusHistory()
    }
    
    class EmailService {
        -String apiKey
        -String senderEmail
        +sendConfirmation(booking, customer)
        +sendReminder(booking, customer)
        +sendCancellation(booking, customer)
        -formatEmailTemplate(template, data)
    }
    
    class TimeSlot {
        -Date date
        -Time startTime
        -Time endTime
        -Boolean isAvailable
        +checkAvailability()
        +reserveSlot()
        +releaseSlot()
    }
    
    class BookingStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        COMPLETED
        CANCELLED
    }
    
    Booking "1" --> "1" Customer : has
    Booking "1" --> "1" ServicePackage : includes
    Booking "1" --> "0..*" BookingStatusLog : tracks
    Booking "1" --> "1" TimeSlot : reserves
    Admin "1" --> "0..*" BookingStatusLog : creates
    EmailService ..> Booking : uses
    EmailService ..> Customer : uses
    Booking --> BookingStatus : has status
```

**Beskrivning:**

**Huvudklasser:**

1. **Booking** - Centrala klassen för en bokning med datum, tid, adress och status
2. **Customer** - Kundinformation och biluppgifter
3. **ServicePackage** - Olika tvättpaket (Basic, Premium, Deluxe) med pris och inkluderade tjänster
4. **Admin** - Administratör med autentisering
5. **BookingStatusLog** - Loggar alla statusändringar (audit trail)
6. **EmailService** - Hanterar e-postkommunikation
7. **TimeSlot** - Tillgängliga tider, förhindrar dubbelbokningar

**Relationer:**
- Booking har en Customer och ett ServicePackage
- Booking kan ha flera StatusLog-poster
- EmailService använder data från Booking och Customer
- BookingStatus är en enum (PENDING, CONFIRMED, COMPLETED, CANCELLED)

---

### 4.3 Sequence Diagram - Bokningsflöde

```mermaid
sequenceDiagram
    actor Customer as Kund
    participant UI as Bokningsformulär
    participant API as Next.js API
    participant Validator as Validering
    participant DB as Databas
    participant Email as E-posttjänst
    
    Customer->>UI: Väljer tvättpaket
    UI->>Customer: Visar formulär
    
    Customer->>UI: Fyller i bokningsdetaljer
    Customer->>UI: Väljer datum & tid
    Customer->>UI: Anger personuppgifter
    
    Customer->>UI: Klickar "Boka"
    UI->>UI: Client-side validering
    
    alt Validering misslyckas
        UI->>Customer: Visar felmeddelanden
    else Validering OK
        UI->>API: POST /api/bookings (bokningsdata)
        
        API->>Validator: Validera data
        Validator->>API: Valideringsresultat
        
        alt Server-validering misslyckas
            API->>UI: 400 Bad Request (fel)
            UI->>Customer: Visar felmeddelanden
        else Validering OK
            API->>DB: Kontrollera tidslot-tillgänglighet
            DB->>API: Tillgänglig status
            
            alt Tidslot upptagen
                API->>UI: 409 Conflict
                UI->>Customer: "Tiden är tyvärr bokad"
            else Tidslot ledig
                API->>DB: Reservera tidslot
                API->>DB: Skapa Customer
                DB->>API: Customer ID
                
                API->>DB: Skapa Booking
                DB->>API: Booking ID + nummer
                
                API->>DB: Skapa StatusLog (PENDING)
                
                par Skicka e-post parallellt
                    API->>Email: Skicka bekräftelse
                    Email->>Email: Formatera e-post
                    Email-->>Customer: Bekräftelsemail
                end
                
                API->>UI: 201 Created (bokningsdata)
                UI->>Customer: Visar bekräftelsesida
                UI->>Customer: Visar bokningsnummer
            end
        end
    end
```

**Beskrivning:**

Detta sekvensdiagram visar hela bokningsflödet:

**Steg-för-steg:**

1. **Formulärinteraktion**
   - Kund väljer tvättpaket och fyller i formuläret
   - Väljer datum och tid

2. **Validering på klientsidan**
   - UI validerar data direkt för snabb feedback
   - Minskar onödiga API-anrop

3. **API-anrop**
   - POST request till `/api/bookings`

4. **Validering på serversidan**
   - Dubbelkollar all data för säkerhet
   - Returnerar fel om något är ogiltigt

5. **Tillgänglighetskontroll**
   - Kollar att tiden är ledig
   - Förhindrar dubbelbokningar

6. **Databasoperationer**
   - Reserverar tidslot
   - Skapar Customer och Booking
   - Loggar initial status (PENDING)

7. **E-post**
   - Skickas parallellt för att inte blockera
   - Fel i e-post stoppar inte bokningen

8. **Bekräftelse**
   - Bekräftelsesida visas med bokningsnummer

---

### 4.4 Activity Diagram - Bokningsprocess

```mermaid
flowchart TD
    Start([Kund startar bokning]) --> SelectPackage[Välj tvättpaket]
    SelectPackage --> ViewDetails{Vill se<br/>detaljer?}
    
    ViewDetails -->|Ja| ShowPackageDetails[Visa paketdetaljer]
    ShowPackageDetails --> ViewDetails
    ViewDetails -->|Nej| EnterAddress[Ange adress]
    
    EnterAddress --> SelectDate[Välj datum]
    SelectDate --> CheckAvailability[Kontrollera tillgängliga tider]
    
    CheckAvailability --> HasSlots{Finns lediga<br/>tider?}
    HasSlots -->|Nej| SuggestAlternative[Föreslå alternativa datum]
    SuggestAlternative --> SelectDate
    
    HasSlots -->|Ja| SelectTime[Välj tid]
    SelectTime --> EnterPersonalInfo[Ange personuppgifter]
    EnterPersonalInfo --> EnterCarInfo[Ange biluppgifter]
    
    EnterCarInfo --> ReviewBooking[Granska bokningssammanfattning]
    ReviewBooking --> ValidateClient[Client-side validering]
    
    ValidateClient --> ClientValid{Validering<br/>OK?}
    ClientValid -->|Nej| ShowErrors[Visa felmeddelanden]
    ShowErrors --> EnterPersonalInfo
    
    ClientValid -->|Ja| SubmitBooking[Skicka bokning till server]
    SubmitBooking --> ValidateServer[Server-side validering]
    
    ValidateServer --> ServerValid{Validering<br/>OK?}
    ServerValid -->|Nej| ReturnErrors[Returnera fel till klient]
    ReturnErrors --> ShowErrors
    
    ServerValid -->|Ja| CheckSlotAgain[Dubbelkolla tidslot]
    CheckSlotAgain --> StillAvailable{Fortfarande<br/>ledig?}
    
    StillAvailable -->|Nej| NotifyConflict[Meddela konflikt]
    NotifyConflict --> SelectTime
    
    StillAvailable -->|Ja| BeginTransaction[(Starta databas-transaktion)]
    BeginTransaction --> ReserveSlot[Reservera tidslot]
    ReserveSlot --> CreateCustomer[Skapa kund i DB]
    CreateCustomer --> CreateBooking[Skapa bokning i DB]
    CreateBooking --> LogStatus[Logga initial status]
    LogStatus --> CommitTransaction[(Commit transaktion)]
    
    CommitTransaction --> SendEmail[Skicka bekräftelsemail]
    
    SendEmail --> EmailSent{Email<br/>skickat?}
    EmailSent -->|Nej| LogEmailError[Logga e-postfel]
    EmailSent -->|Ja| LogEmailSuccess[Logga e-postsuccess]
    
    LogEmailError --> ShowConfirmation
    LogEmailSuccess --> ShowConfirmation[Visa bekräftelsesida]
    
    ShowConfirmation --> DisplayBookingNumber[Visa bokningsnummer]
    DisplayBookingNumber --> End([Bokning klar])
    
    style Start fill:#e1f5ff
    style End fill:#c8e6c9
    style BeginTransaction fill:#fff9c4
    style CommitTransaction fill:#fff9c4
    style ShowErrors fill:#ffcdd2
    style NotifyConflict fill:#ffcdd2
```

**Beskrivning:**

Detta aktivitetsdiagram visar bokningsprocessen från start till slut:

**Huvudsteg:**

1. **Paketval**
   - Kund väljer tvättpaket
   - Kan se detaljer om den vill

2. **Plats och tid**
   - Anger adress
   - Väljer datum och tid
   - Alternativa datum visas om ingen tid är ledig

3. **Information**
   - Personuppgifter
   - Biluppgifter
   - Granska innan bokning

4. **Validering**
   - Först på klientsidan (snabb feedback)
   - Sen på serversidan (säkerhet)

5. **Databas**
   - All data sparas i en transaktion
   - Om något misslyckas rullas allt tillbaka

6. **E-post**
   - Skickas efter att bokningen är sparad
   - Loggas oavsett om det lyckas eller inte

7. **Klart**
   - Bekräftelse visas med bokningsnummer

**Beslutspunkter:**
- Finns lediga tider?
- Validering OK?
- Tidslot fortfarande ledig?
- E-post skickat?

---

### 4.5 Entity-Relationship Diagram (ERD)

```mermaid
erDiagram
    CUSTOMER ||--o{ BOOKING : makes
    SERVICE_PACKAGE ||--o{ BOOKING : includes
    BOOKING ||--o{ BOOKING_STATUS_LOG : has
    ADMIN ||--o{ BOOKING_STATUS_LOG : creates
    BOOKING ||--|| TIME_SLOT : reserves
    
    CUSTOMER {
        string id PK
        string name
        string email UK
        string phone
        string car_model
        string license_plate
        datetime created_at
        datetime updated_at
    }
    
    BOOKING {
        string id PK
        string booking_number UK
        string customer_id FK
        string service_package_id FK
        string time_slot_id FK
        string address
        string postal_code
        string city
        enum status
        text special_requests
        decimal total_price
        datetime created_at
        datetime updated_at
    }
    
    SERVICE_PACKAGE {
        string id PK
        string name
        text description
        decimal price
        json included_services
        integer duration_minutes
        boolean is_active
        datetime created_at
    }
    
    BOOKING_STATUS_LOG {
        string id PK
        string booking_id FK
        string admin_id FK
        enum old_status
        enum new_status
        text notes
        datetime timestamp
    }
    
    ADMIN {
        string id PK
        string email UK
        string password_hash
        string role
        datetime last_login
        datetime created_at
    }
    
    TIME_SLOT {
        string id PK
        date booking_date
        time start_time
        time end_time
        boolean is_available
        datetime created_at
    }
```

**Beskrivning:**

**Tabeller:**

1. **CUSTOMER** - Kundinformation (namn, e-post, telefon, biluppgifter)
2. **BOOKING** - Bokning med datum, tid, adress, status och pris
3. **SERVICE_PACKAGE** - Tjänstepaket med namn, beskrivning och pris
4. **BOOKING_STATUS_LOG** - Loggar statusändringar med tidsstämpel
5. **ADMIN** - Administratörer med e-post och lösenord (hash)
6. **TIME_SLOT** - Tillgängliga tider med datum och tid

**Relationer:**
- En kund kan ha flera bokningar
- Ett tjänstepaket kan användas i många bokningar
- En bokning har många statusloggar
- En admin kan skapa många statusloggar
- En bokning reserverar exakt en tidslot

**Nycklar:**
- PK = Primary Key (unik identifierare)
- FK = Foreign Key (referens till annan tabell)
- UK = Unique Key (måste vara unikt, t.ex. e-post)

---

## 5. Sammanfattning

Detta dokument presenterar systemdesignen för Washify, ett bokningssystem för mobil biltvätt byggt med Next.js.

### Requirements
- 20 funktionella krav som beskriver vad systemet ska göra
- 15 icke-funktionella krav för prestanda, säkerhet, användbarhet osv.

### Use Cases
- 5 use cases med detaljerade flöden:
  - Boka biltvätt (UC-001)
  - Visa bokningar - Admin (UC-002)
  - Uppdatera bokningsstatus (UC-003)
  - Admin-inloggning (UC-004)
  - Se bokningsdetaljer - Kund (UC-005)

### Epics & User Stories
- 4 epics med totalt 17 user stories:
  - Epic 1: Kundbokningssystem (5 stories)
  - Epic 2: Admin-hanteringssystem (5 stories)
  - Epic 3: Systemintegration och säkerhet (4 stories)
  - Epic 4: Användarupplevelse och design (4 stories)

### UML-diagram
- 5 diagram som visar systemet från olika perspektiv:
  1. Use Case Diagram - aktörer och interaktioner
  2. Class Diagram - systemets struktur
  3. Sequence Diagram - bokningsflödet
  4. Activity Diagram - bokningsprocessen
  5. ER Diagram - databasstrukturen

### Teknisk implementering
Systemet kommer byggas med:
- Next.js 15 med App Router och Server Actions
- Databas (MongoDB eller Supabase)
- E-posttjänst (Resend/SendGrid)
- Autentisering för admin
- Responsiv design

### Fokus för examensarbetet
Kärnfunktionalitet som ska demonstreras:
- Bokningsflöde från start till bekräftelse
- Admin-hantering av bokningar
- Databasintegration och validering
- E-postbekräftelser

Möjliga framtida förbättringar (ej del av MVP):
- Betalningsintegration
- Kundkonton med historik
- Ruttoptimering
- Real-time uppdateringar

---

**Projektinformation:**
- **Student:** Jan Elia
- **Klass:** SJPI24
- **Program:** Backend/Fullstack-utveckling
- **Handledare:** TBD
- **Planerad examination:** Vecka 4, 2026

---

## Referenser

- Next.js Official Documentation: https://nextjs.org/docs
- UML 2.5 Specification: https://www.omg.org/spec/UML/
- Agile User Story Best Practices: https://www.atlassian.com/agile/project-management/user-stories
- Database Design Principles: https://www.postgresql.org/docs/current/tutorial.html

---


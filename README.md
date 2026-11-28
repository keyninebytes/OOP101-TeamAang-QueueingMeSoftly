<!-- README.md -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="branding/png/qms-lockup-dark@2x.png">
    <img src="branding/png/qms-lockup@2x.png" alt="Queueing Me Softly" width="480">
  </picture>
</p>

# Queueing Me Softly

Offline-first TODA dispatch and driver net-profit tracker.
OOP 101 · Batangas State University · Team-Aang · IT 2107

Pure Java 17 backend (`com.sun.net.httpserver`, no frameworks, no libraries) and a vanilla HTML/CSS/JS frontend.

## Key Features

- **Live FIFO tricycle queue.** Units line up in a custom-built `DoublyLinkedList` / `CustomQueue`, with Now Boarding and Next in Queue always on screen, plus move-up, move-to-front and remove.
- **Smart batch boarding.** Parties go to the first unit heading their way with enough seats. Big parties can be split across tricycles or kept together, with a receipt preview before confirming.
- **Discounted fares.** Per-passenger base fares with a configurable discount (default 20%) for Senior Citizens, Students and PWDs, shown as a mixed-fare breakdown.
- **Special Trip Override.** Turns an empty unit into a private hire at a flat rate or base fare × multiplier, bypassing seat capacity.
- **One-tap dispatch.** Dispatching a unit logs the trip, credits the driver and moves the line forward.
- **Driver roster and status.** Register drivers and body numbers (T-001…), and set Active, On Break or Maintenance. Off-duty drivers leave the queue automatically.
- **Expenses and net profit.** Log fuel, boundary, terminal and meal expenses per driver. Net Profit is always Gross Earnings − Total Expenses.
- **Fare & destination manager.** Add, edit and disable Batangas routes (Calumpang, SM City, Poblacion, Batangas Pier, Alangilan) and their base fares.
- **Trip Summary analytics.** Gross, expenses, net profit, trips and passengers with daily charts, per-route and per-driver breakdowns, and insights for today, 7 days, 30 days or a custom range.
- **Records & logs.** Searchable dispatch history saved to daily CSV files and a plain-text journal, with CSV export.
- **Personalized appearance.** Light, dark or auto mode and TODA color schemes with a live preview. The logo and favicon follow the chosen colors.
- **Offline-first and responsive.** Runs entirely on the terminal computer with no cloud. Sidebar on desktop and an iOS-style bottom bar on phones.

## Sample Screenshots

### Dashboard
![Dashboard](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/sample%20screensots/Screenshot%202026-11-28%20212553.png)

### Queue
![Queue](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/sample%20screensots/Screenshot%202026-11-28%20212626.png)

### Drivers
![Drivers](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/sample%20screensots/Screenshot%202026-11-28%20212639.png)

### Fare & Destination
![Fare & Destination](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/sample%20screensots/Screenshot%202026-11-28%20212711.png)

### Trip Summary
![Trip Summary](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/sample%20screensots/Screenshot%202026-11-28%20212724.png)

### Records & Logs
![Records & Logs](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/sample%20screensots/Screenshot%202026-11-28%20212737.png)

### Settings
![Settings](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/sample%20screensots/Screenshot%202026-11-28%20212758.png)

## Run it

You need **JDK 17 or newer** (`javac -version` should print 17+). Nothing else.

| | Windows | macOS / Linux |
|---|---|---|
| Start the app | double-click `run.bat` | `./run.sh` |
| Run self tests | double-click `test.bat` | `./test.sh` |

Then open **http://localhost:8080** in a browser.

Manual commands, if you prefer:

```
javac --release 17 -encoding UTF-8 -d out -sourcepath src src/com/toda/Main.java src/com/toda/SelfTest.java
java -cp out com.toda.Main
```

Options: `--port 8081`, `--data <folder>`, `--no-demo-history` (seed routes and drivers but no sample trips).

**First run** seeds five Batangas routes (Calumpang, SM City, Poblacion, Batangas Pier, Alangilan), drivers T-001 to T-008, a live queue, and six days of sample trips and expenses for the charts.
**Reset to a fresh demo:** stop the server and delete the `data/` folder.

## Where the data goes

| File | What |
|---|---|
| `data/logs/dispatch_logs_YYYY-MM-DD.csv` | One row per dispatch: `TripID, Timestamp, BodyNo, DriverName, Destination, RegularPax, DiscountedPax, TripType, TotalFare` |
| `data/logs/dispatch_logs.txt` | Human-readable journal of every dispatch and expense |
| `data/logs/expense_logs.csv` | Every logged expense |
| `data/state.json` | Settings, routes, roster, expenses and the live queue (survives restarts) |

## Project structure

```
src/com/toda/
  Main.java                 wires store → logger → dispatcher → HTTP server
  SelfTest.java             46 checks, no JUnit needed
  model/                    Person (abstract), Driver, Passenger, Trip (abstract),
                            RegularTrip, SpecialTrip, FareCalculator, QueuedTricycle,
                            Destination, ExpenseRecord, TerminalSettings, TripRecord ...
  structure/                Node, DoublyLinkedList<T>, CustomQueue<T>, TricycleQueue
  service/                  TerminalDispatcher (business rules), TripLogger (CSV/TXT),
                            DataStore (state.json), AnalyticsService, SeedData
  controller/               Router, ApiController, StaticFileHandler, ApiRequest/Response
  exception/                TerminalException + Duplicate/Capacity/InvalidInput/EmptyQueue/NotFound
  util/                     Json (own parser/writer), Csv, Money, RequestBody
web/
  index.html, css/styles.css, js/app.js
docs/
  uml-class-diagram.mmd     UML class diagram source (Mermaid)
  uml-class-diagram.svg/.png rendered diagram
  screenshots/              sample screenshots used below
branding/                   logo, icons and palette
```

## Where each OOP pillar lives (for the rubric)

| Pillar | Where to look |
|---|---|
| **Abstraction & Inheritance** | `Person` is abstract with `getDetails()`; `Driver` and `Passenger` extend it. `Trip` is abstract; `RegularTrip` and `SpecialTrip` extend it. `TerminalException` is abstract; five exceptions extend it. |
| **Encapsulation** | Every model field is `private`. Setters validate and throw (negative fares/expenses, blank body numbers, discounted > party size, boarding past `maxCapacity`). `Driver.getExpenses()` and `CustomQueue.toList()` return read-only views. Money only changes through `addEarnings()` / `recordExpense()`. |
| **Custom data structure** | `DoublyLinkedList<T>` (own nodes, head/tail pointers) → `CustomQueue<T>` (`enqueue`, `dequeue`, `peek`, `remove`, `moveToFront`, `moveUp`, stable `sort`, `toList`) → `TricycleQueue` (`removeByBodyNumber` etc.). `java.util.LinkedList` is never used. |
| **Polymorphism** | `FareCalculator.calculateFare()` is implemented by `RegularTrip` (per head, 20% discount) and `SpecialTrip` (flat rate or base × multiplier). `TerminalDispatcher.buildTrip()` is the only place that picks the subclass; everything after is a plain `trip.calculateFare()` call. Exceptions map to HTTP codes through the overridden `getHttpStatus()`, with no `instanceof` chain. |
| **Exception handling** | Services throw domain exceptions; `Router.handle()` catches them once and returns `{"ok":false,"error":{"code","message"}}` with 400 / 404 / 409. The frontend shows them as toasts. |

Net Profit is always `Gross Earnings − Total Expenses` (`Driver.getNetProfit()`, `AnalyticsService`).

## UML Class Diagram

Generated from the Java source in `src/com/toda`. GitHub renders the Mermaid block below; a static copy is in [`docs/uml-class-diagram.svg`](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/docs/uml-class-diagram.png) and [`docs/uml-class-diagram.png`](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/docs/uml-class-diagram.png), and the source is [`docs/uml-class-diagram.mmd`](https://github.com/keyninebytes/OOP101-TeamAang-QueueingMeSoftly/blob/main/docs/uml-class-diagram.png).

```mermaid
%% UML class diagram for Queueing Me Softly, generated from src/com/toda
classDiagram
    direction TB

    %% ---------- util ----------
    class JsonSerializable {
        <<interface>>
        +toJson() Map~String,Object~
    }

    %% ---------- model: people ----------
    class Person {
        <<abstract>>
        -String id
        -String name
        -String contactNumber
        #Person(id, name, contactNumber)
        +getDetails()* String
        +getRole()* String
        +getId() String
        +getName() String
        +setName(String) void
        +getContactNumber() String
        +setContactNumber(String) void
    }
    class Driver {
        -String licenseNumber
        -String assignedTricycleBodyNo
        -DriverStatus status
        -double grossEarnings
        -double totalExpenses
        -int tripsCompleted
        -int passengersServed
        -List~ExpenseRecord~ expenses
        +getDetails() String
        +addEarnings(double) void
        +completeTrip(double fare, int passengers) void
        +recordExpense(String category, double amount) ExpenseRecord
        +getGrossEarnings() double
        +getTotalExpenses() double
        +getNetProfit() double
        +getExpenses() List~ExpenseRecord~
        +getStatus() DriverStatus
        +setStatus(DriverStatus) void
        +normalizeBodyNumber(String)$ String
    }
    class Passenger {
        -String destination
        -int partySize
        -int discountCount
        +getDetails() String
        +getPartySize() int
        +setPartySize(int) void
        +getDiscountCount() int
        +setDiscountCount(int) void
        +getRegularCount() int
    }
    class DriverStatus {
        <<enumeration>>
        ACTIVE
        ON_BREAK
        MAINTENANCE
        INACTIVE
        +canQueue() boolean
        +parse(String)$ DriverStatus
    }
    class ExpenseCategory {
        <<enumeration>>
        FUEL
        BOUNDARY
        TERMINAL
        MEALS
        +parse(String)$ ExpenseCategory
    }
    class ExpenseRecord {
        <<final>>
        -String id
        -String driverId
        -ExpenseCategory category
        -double amount
        -LocalDateTime timestamp
        -String note
    }

    %% ---------- model: trips & fares ----------
    class FareCalculator {
        <<interface>>
        +calculateFare() double
        +getFareBreakdown() List~FareLine~
    }
    class Trip {
        <<abstract>>
        -String tripId
        -LocalDateTime timestamp
        -String bodyNumber
        -String driverName
        -String destination
        -int regularPax
        -int discountedPax
        -double baseFare
        +getTripType()* String
        +toRecord() TripRecord
        +getTotalPax() int
    }
    class RegularTrip {
        -double discountRate
        +getDiscountedUnitFare() double
        +calculateFare() double
        +getFareBreakdown() List~FareLine~
        +getTripType() String
    }
    class SpecialTrip {
        -boolean flatRateMode
        -double multiplier
        -double flatRate
        +calculateFare() double
        +getFareBreakdown() List~FareLine~
        +getTripType() String
    }
    class FareLine {
        <<record>>
        String label
        int quantity
        double unitPrice
        double amount
    }
    class TripRecord {
        <<final>>
        -String tripId
        -LocalDateTime timestamp
        -String bodyNumber
        -String tripType
        -double totalFare
        +fromCsv(String)$ TripRecord
        +toCsvRow() String
        +toTxtLine() String
    }

    %% ---------- model: terminal ----------
    class QueuedTricycle {
        -String bodyNumber
        -String driverId
        -int maxCapacity
        -String destinationId
        -int regularPax
        -int discountedPax
        -boolean specialTrip
        -List~Passenger~ parties
        +canAccept(String destId, int seats) boolean
        +board(Passenger, String destId, String destName) void
        +enableSpecialTrip(String, String, int) void
        +disableSpecialTrip() void
        +clearPassengers() void
        +getCurrentPassengers() int
        +getRemainingSeats() int
        +getQueueStatus() QueueStatus
    }
    class QueueStatus {
        <<enumeration>>
        IN_QUEUE
        BOARDING
        SPECIAL_TRIP
    }
    class Destination {
        -String id
        -String name
        -double baseFare
        -boolean active
        +setBaseFare(double) void
        +slugify(String)$ String
    }
    class TerminalSettings {
        -String terminalName
        -int defaultMaxCapacity
        -double discountRate
        -SpecialMode specialMode
        -double specialMultiplier
        -double specialFlatRate
        -boolean autoRouteSorting
        -String theme
        +copy() TerminalSettings
        +withUpdates(RequestBody) TerminalSettings
    }

    %% ---------- structure (custom FIFO) ----------
    class Node~T~ {
        T data
        Node~T~ prev
        Node~T~ next
    }
    class DoublyLinkedList~T~ {
        -Node~T~ head
        -Node~T~ tail
        -int size
        +addLast(T) void
        +addFirst(T) void
        +removeFirst() T
        +removeIf(Predicate) T
        +moveToFront(Predicate) boolean
        +moveUp(Predicate) boolean
        +stableSort(Comparator) void
        +toList() List~T~
    }
    class CustomQueue~T~ {
        -DoublyLinkedList~T~ list
        +enqueue(T) void
        +dequeue() T
        +peek() T
        +remove(Predicate) T
        +moveToFront(Predicate) boolean
        +moveUp(Predicate) boolean
        +sort(Comparator) void
        +size() int
        +toList() List~T~
    }
    class TricycleQueue {
        +findByBodyNumber(String) QueuedTricycle
        +removeByBodyNumber(String) QueuedTricycle
        +moveToFront(String) boolean
        +moveUp(String) boolean
        +positionOf(String) int
    }

    %% ---------- service ----------
    class TerminalDispatcher {
        -Map~String,Driver~ drivers
        -Map~String,Destination~ destinations
        -TricycleQueue queue
        -TripLogger logger
        -DataStore store
        -TerminalSettings settings
        +registerDriver(RequestBody) Driver
        +setDriverStatus(String, String) Map
        +enqueue(String bodyNo) QueuedTricycle
        +previewBoarding(RequestBody) BoardingPlan
        +board(RequestBody) Map
        +setSpecialTrip(String, RequestBody) QueuedTricycle
        +dispatch(String bodyNo) Map
        +logExpense(RequestBody) ExpenseRecord
        +dashboard() Map
        +analytics(LocalDate, LocalDate) Map
        +persist() void
        +restore(Map) void
    }
    class TripLogger {
        -Path logDir
        -List~TripRecord~ records
        +append(TripRecord) void
        +appendExpense(Driver, ExpenseRecord) void
        +getAll() List~TripRecord~
        +nextTripId(LocalDate) String
    }
    class DataStore {
        -Path stateFile
        +save(Map) void
        +load() Map
        +backupCorrupt(Exception) void
    }
    class AnalyticsService {
        -List~TripRecord~ trips
        -Collection~Driver~ drivers
        -int seatCapacity
        +summarize(LocalDate from, LocalDate to) Map
    }
    class BoardingPlan {
        -List~FareLine~ receipt
        -double totalFare
        -List~SeatAllocation~ wholeOption
        -List~SeatAllocation~ splitOption
        +fitsFirstUnit() boolean
        +choiceRequired() boolean
    }
    class SeatAllocation {
        <<record>>
        String bodyNumber
        String driverName
        int queuePosition
        int regular
        +seats() int
    }
    class SeedData {
        <<final>>
        +seed(TerminalDispatcher, boolean)$ void
    }

    %% ---------- controller ----------
    class HttpHandler {
        <<interface>>
        com.sun.net.httpserver
        +handle(HttpExchange) void
    }
    class Router {
        -List~Route~ routes
        +get(String, RouteHandler) Router
        +post(String, RouteHandler) Router
        +put(String, RouteHandler) Router
        +delete(String, RouteHandler) Router
        +handle(HttpExchange) void
    }
    class RouteHandler {
        <<interface>>
        +handle(ApiRequest) Object
    }
    class ApiController {
        -TerminalDispatcher terminal
        +buildRouter() Router
    }
    class ApiRequest {
        -String method
        -Map pathParams
        -String rawBody
        +path(String) String
        +query(String) String
        +body() RequestBody
    }
    class ApiResponse {
        -int status
        -String contentType
        +json(int, Object)$ ApiResponse
        +error(int, String, String)$ ApiResponse
        +download(String, String, String)$ ApiResponse
    }
    class StaticFileHandler {
        -Path root
        +handle(HttpExchange) void
    }
    class RequestBody {
        +getString(String) String
        +getDouble(String) double
        +getInt(String) int
        +optBoolean(String, boolean) boolean
    }
    class Main {
        <<final>>
        +main(String[])$ void
    }

    %% ---------- exceptions ----------
    class TerminalException {
        <<abstract>>
        +getHttpStatus()* int
        +getErrorCode()* String
    }
    class DuplicateEntryException {
        +getHttpStatus() int
    }
    class CapacityExceededException {
        +getHttpStatus() int
    }
    class InvalidInputException {
        +getHttpStatus() int
    }
    class EmptyQueueException {
        +getHttpStatus() int
    }
    class NotFoundException {
        +getHttpStatus() int
    }

    %% ---------- inheritance / realization ----------
    JsonSerializable <|.. Person
    Person <|-- Driver
    Person <|-- Passenger
    FareCalculator <|.. Trip
    JsonSerializable <|.. Trip
    Trip <|-- RegularTrip
    Trip <|-- SpecialTrip
    CustomQueue <|-- TricycleQueue : CustomQueue~QueuedTricycle~
    HttpHandler <|.. Router
    HttpHandler <|.. StaticFileHandler
    Exception <|-- TerminalException
    TerminalException <|-- DuplicateEntryException
    TerminalException <|-- CapacityExceededException
    TerminalException <|-- InvalidInputException
    TerminalException <|-- EmptyQueueException
    TerminalException <|-- NotFoundException

    %% ---------- associations ----------
    DoublyLinkedList *-- "0..*" Node : head / tail
    CustomQueue *-- "1" DoublyLinkedList : list
    TerminalDispatcher *-- "1" TricycleQueue : queue
    TerminalDispatcher o-- "0..*" Driver : drivers
    TerminalDispatcher o-- "0..*" Destination : destinations
    TerminalDispatcher *-- "1" TerminalSettings : settings
    TerminalDispatcher --> TripLogger : logger
    TerminalDispatcher --> DataStore : store
    TerminalDispatcher ..> RegularTrip : builds
    TerminalDispatcher ..> SpecialTrip : builds
    TerminalDispatcher ..> BoardingPlan : creates
    TerminalDispatcher ..> AnalyticsService : uses
    TricycleQueue o-- "0..*" QueuedTricycle
    QueuedTricycle o-- "0..*" Passenger : parties
    QueuedTricycle ..> Driver : for
    QueuedTricycle *-- QueueStatus : nested enum
    Driver --> DriverStatus : status
    Driver *-- "0..*" ExpenseRecord : expenses
    ExpenseRecord --> ExpenseCategory
    Trip ..> TripRecord : toRecord()
    FareCalculator ..> FareLine
    TripLogger o-- "0..*" TripRecord : records
    AnalyticsService --> TripRecord
    BoardingPlan *-- "0..*" SeatAllocation
    BoardingPlan *-- "0..*" FareLine : receipt
    SeedData ..> TerminalDispatcher : seeds
    ApiController --> TerminalDispatcher : terminal
    ApiController ..> Router : builds
    Router o-- "0..*" RouteHandler : routes
    RouteHandler ..> ApiRequest
    Router ..> ApiResponse
    Router ..> TerminalException : catches
    ApiRequest ..> RequestBody
    Main ..> ApiController
    Main ..> StaticFileHandler
    Main ..> TerminalDispatcher
```

**Reading it:** `<|--` is inheritance, `<|..` is implementing an interface, `*--` is composition (owns), `o--` is aggregation (holds), `-->` is an association and `..>` is a dependency (creates or uses). `DuplicateEntryException` and `CapacityExceededException` return 409, `InvalidInputException` 400 and `NotFoundException` 404.

## How the main features behave

- **Smart batch boarding:** a party goes to the first unit in FIFO order that is unassigned or already heading to the same destination and has enough seats. If it does not fit the first eligible unit, the drawer offers **Split across tricycles** or **Keep the party together** on the next unit with room. A receipt preview shows the mixed fare (e.g. 2 regular + 1 student) before you confirm.
- **Special Trip Override:** locks an empty unit as a private hire, bypasses seat capacity and discounts, applies the special rate from Settings, and moves the unit to #1.
- **Status changes:** setting a queued driver to On Break or Maintenance removes them from the line. Their earnings and expenses are kept. It is blocked while passengers are aboard.
- **Auto-Route Sorting (Settings):** boarding units move ahead of empty ones, and parties fill units already heading their way first. FIFO order holds inside each group.

## REST endpoints

`GET /api/dashboard` · `GET|POST /api/queue` · `DELETE /api/queue/{bodyNo}` · `POST /api/queue/{bodyNo}/move-up|move-front|clear|special` · `POST /api/board/preview` · `POST /api/board` · `POST /api/dispatch` · `GET|POST /api/drivers` · `GET|PUT|DELETE /api/drivers/{id}` · `PUT /api/drivers/{id}/status` · `GET|POST /api/destinations` · `PUT|DELETE /api/destinations/{id}` · `GET|POST /api/expenses` · `GET /api/logs` · `GET /api/logs/export` · `GET /api/analytics?range=today|7d|30d|custom` · `GET|PUT /api/settings`

Everything runs locally. No cloud, GPS or online payments.

## Contributors

| Name | Role | Contribution | Email |
|---|---|---|---|
| **Keenan Sebastian Rustia** | Frontend and some backend | Designed and built the Apple-inspired web interface (dashboard, queue, drivers, fares, trip summary, records and settings screens, responsive sidebar and bottom navigation, theming) and helped wire it to the Java REST endpoints. | keenansebastian24@gmail.com |
| **Zedrick De Torres** | Backend | Built the pure Java core: the `Person`/`Driver`/`Passenger` and `Trip` hierarchies, the custom `DoublyLinkedList`/`CustomQueue`, the `TerminalDispatcher` business rules, CSV/TXT persistence and the HTTP router. | zdtorres15@gmail.com |
| **Russel Santos** | Testing and backend | Wrote and ran the `SelfTest` checks covering fares, discounts, queue order, capacity and exceptions, and worked on backend validation, custom exceptions and error handling. | russelsantos371@gmail.com |

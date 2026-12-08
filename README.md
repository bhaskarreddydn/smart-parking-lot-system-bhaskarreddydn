# Smart Parking Lot System - Low-Level Design (LLD in TypeScript)

[![TypeScript](https://img.shields.io/badge/TypeScript-5.6%2B-blue.svg)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-v18%2B%20%7C%20v24-green.svg)](https://nodejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/Tests-21%2F21%20Passing-brightgreen.svg)]()
[![Design Patterns](https://img.shields.io/badge/Design%20Patterns-SOLID%20%7C%20Strategy%20%7C%20Factory%20%7C%20Observer%20%7C%20Singleton-orange.svg)]()

> **Project Objective**: Low-Level Design (LLD) and object-oriented backend architecture written in **TypeScript** for an urban multi-floor smart parking lot system. The system automates vehicle entry and exit management, parking space allocation based on vehicle size and proximity, real-time availability updates across floors, dynamic fee calculations, and multi-gate concurrency control to prevent double booking.

---

## 📑 Table of Contents
1. [Core Requirements & Features](#-core-requirements--features)
2. [Prerequisites: Core Enums & Value Types](#-prerequisites-core-enums--value-types)
3. [TypeScript OOP Design & Patterns](#-typescript-oop-design--patterns)
4. [Architecture & UML Diagrams](#-architecture--uml-diagrams)
   - [Class Diagram](#class-diagram)
   - [Class-by-Class Guide (Sequential, Dependency Order)](#class-by-class-guide-sequential-dependency-order)
   - [Vehicle Check-In Flow](#vehicle-check-in-flow)
   - [Vehicle Check-Out Flow](#vehicle-check-out-flow)
   - [Database Entity-Relationship (ER) Diagram](#database-entity-relationship-er-diagram)
5. [Spot Allocation Algorithm](#-spot-allocation-algorithm)
6. [Fee Calculation & Dynamic Pricing](#-fee-calculation--dynamic-pricing)
7. [Concurrency & Race Condition Handling](#-concurrency--race-condition-handling)
8. [Database Schema DDL](#-database-schema-ddl)
9. [Project Structure (TypeScript)](#-project-structure-typescript)
10. [How to Run the Simulation (`main.ts`)](#-how-to-run-the-simulation-maints)
11. [Running the Test Suite](#-running-the-test-suite)

---

## 🎯 Core Requirements & Features

1. **Automatic Spot Allocation**:
   - Assigns available parking spots based on vehicle type:
     - `MOTORCYCLE`: Fits in `SMALL`, `MEDIUM`, or `LARGE` spots.
     - `CAR`: Fits in `MEDIUM` or `LARGE` spots.
     - `BUS` / `TRUCK`: Fits strictly in `LARGE` spots.
     - `ELECTRIC`: Fits in `ELECTRIC` (with EV charging) or `MEDIUM`/`LARGE` spots.
   - Configurable strategies: **Nearest Spot Strategy** (lowest floor + minimal walking distance) or **Best Fit Strategy** (smallest compatible spot type to avoid resource waste).

2. **Check-In & Check-Out Management**:
   - Generates unique parking tickets upon arrival at any entrance gate.
   - Records license plate, assigned spot ID, floor number, timestamp, and gate.
   - Prevents duplicate check-in attempts for vehicles already in the facility.

3. **Dynamic Fee Calculation**:
   - **15-minute Grace Period**: Exiting within 15 minutes incurs **\$0** fee.
   - **Hourly Rates**: Tiered by vehicle type (`Motorcycle: $10/hr`, `Car: $20/hr`, `EV: $25/hr`, `Bus: $50/hr`).
   - **Occupancy Surge Pricing**: Real-time multiplier triggers when parking occupancy exceeds 80% (1.5x) or 95% (2.0x).
   - Partial hours are rounded up.

4. **Real-Time Display Boards (Observer Pattern)**:
   - Digital display boards at each floor entrance and main entry gate update counts automatically when spots are occupied or vacated.

5. **Multi-Gate Concurrency Control**:
   - Multiple entry and exit gates operate concurrently.
   - Asynchronous Mutex locks prevent race conditions and eliminate double booking.

---

## 🧩 Prerequisites: Core Enums & Value Types

Before reading the classes and diagrams below, it helps to know the fixed **enum** (enumeration) types used across the system. Think of enums as a strict dropdown list of allowed values so invalid strings can never be passed around:

| Enum Name | Allowed Values | Where It Is Used & Why |
| :--- | :--- | :--- |
| **`VehicleType`** | `MOTORCYCLE`, `CAR`, `BUS`, `ELECTRIC` | Identifies what kind of vehicle is entering. Determines which parking spots it can fit into and its hourly rate. |
| **`SpotType`** | `SMALL`, `MEDIUM`, `LARGE`, `ELECTRIC` | Classifies each physical parking slot by size/capability (e.g., `ELECTRIC` spots have EV chargers). |
| **`TicketStatus`** | `ACTIVE`, `PAID`, `COMPLETED` | Tracks the lifecycle of a parking session: `ACTIVE` while parked, `PAID` after payment succeeds, `COMPLETED` once the spot is vacated and barrier opens. |
| **`PaymentMethod`** | `CASH`, `CARD`, `UPI` | Records how the driver paid at exit. |
| **`PaymentStatus`** | `SUCCESS`, `FAILED`, `PENDING` | Tracks whether the payment transaction went through. |

---

## 🏗️ TypeScript OOP Design & Patterns

The architecture strictly adheres to **SOLID** principles with strong static typing:

| Design Pattern | TypeScript Component | Purpose |
| :--- | :--- | :--- |
| **Strategy Pattern** | `interface IAllocationStrategy`<br>`NearestSpotStrategy`<br>`BestFitStrategy` | Encapsulates spot search algorithms and allows switching allocation policies at runtime without modifying client code. |
| **Strategy Pattern** | `interface IPricingStrategy`<br>`HourlyPricingStrategy`<br>`DynamicPricingStrategy` | Decouples fee calculation logic from ticket checkout, enabling surge pricing or special rate cards. |
| **Factory Pattern** | `VehicleFactory`<br>`SpotFactory` | Centralizes creation and type validation of vehicles and parking spots. |
| **Observer Pattern** | `DisplayBoard`<br>`Floor.notifyDisplayBoard()` | Floor and master display boards subscribe to spot occupancy changes and update real-time counts automatically. |
| **Singleton / Facade** | `ParkingLotService` | Serves as the central API facade coordinating gates, floors, allocation, tickets, and concurrency locks. |
| **Mutex / Lock Pattern** | `ConcurrencyManager`<br>`Mutex` | Serializes critical spot allocation sections across parallel gates to guarantee zero double-booking. |

---

## 📊 Architecture & UML Diagrams

### Class Diagram

```mermaid
classDiagram
    %% ========================================================================
    %% 1. VEHICLE HIERARCHY (Base prerequisite - no dependencies on other classes)
    %% ========================================================================
    %% Abstract base class: defines common fields/methods for all vehicles.
    class Vehicle {
        <<abstract>>
        -String licensePlate %% Unique plate ID, e.g. "KA-01-AB-1234"
        -VehicleType type %% From VehicleType enum (MOTORCYCLE, CAR, BUS, ELECTRIC)
        +getLicensePlate() String
        +getType() VehicleType
    }

    %% Concrete subclasses: each EXTENDS Vehicle ("is-a" relationship)
    %% and defines which SpotTypes it can fit into.
    class Motorcycle {
    }
    class Car {
    }
    class Bus {
    }
    class ElectricCar {
    }

    %% "<|--" means "is extended by" (Inheritance)
    Vehicle <|-- Motorcycle : extends
    Vehicle <|-- Car : extends
    Vehicle <|-- Bus : extends
    Vehicle <|-- ElectricCar : extends

    %% ========================================================================
    %% 2. DISPLAY BOARD (Prerequisite for Floor)
    %% ========================================================================
    %% Real-time availability board (Observer Pattern) updated whenever spots change.
    class DisplayBoard {
        -String id %% Unique board ID, e.g. "DISPLAY-F1"
        -Int totalSpots %% Total spots on this floor
        -Int occupiedSpots %% Currently occupied spots
        -Map availableByType %% Free count per SpotType (SMALL, MEDIUM, LARGE, ELECTRIC)
        +update(List~ParkingSpot~) void
    }

    %% ========================================================================
    %% 3. FLOOR (Prerequisite for ParkingSpot - defines floorNumber)
    %% ========================================================================
    %% Represents one level in the garage; owns its DisplayBoard and ParkingSpots.
    class Floor {
        -Int floorNumber %% Primary level number (e.g. 1, 2) -> passed into each ParkingSpot
        -String name %% Display label, e.g. "Floor 1"
        -Map spots %% Map of spotId -> ParkingSpot on this floor
        -DisplayBoard displayBoard %% From DisplayBoard class above
        +addSpot(ParkingSpot) void
        +getAvailableSpots() List
        +notifyDisplayBoard() void
    }

    %% ========================================================================
    %% 4. PARKING SPOT (Depends on Floor.floorNumber, SpotType, and Vehicle)
    %% ========================================================================
    %% Represents one physical parking slot on a Floor.
    class ParkingSpot {
        -String id %% Unique slot ID combining floor + spot, e.g. "F1-S01"
        -Int floorNumber %% Comes from Floor.floorNumber defined above (e.g. 1)
        -Int spotNumber %% Sequential slot number on that floor (e.g. 1, 2, 3)
        -SpotType spotType %% From SpotType enum (SMALL, MEDIUM, LARGE, ELECTRIC)
        -Int distanceFromEntry %% Walking distance score from entrance (lower = closer)
        -Boolean isOccupied %% true if a vehicle is currently parked here
        -Vehicle currentVehicle %% References Vehicle class above (null when vacant)
        +canFitVehicle(Vehicle) Boolean
        +assignVehicle(Vehicle) void
        +vacate() Vehicle
    }

    %% ========================================================================
    %% 5. TICKET & PAYMENT (Transaction layer - depends on Vehicle & ParkingSpot)
    %% ========================================================================
    %% Created at Check-In; links a Vehicle to its assigned ParkingSpot.
    class Ticket {
        -String ticketId %% Auto-generated ticket ID, e.g. "TKT-1700001-001"
        -String licensePlate %% Comes from Vehicle.licensePlate above
        -String spotId %% Comes from ParkingSpot.id above (e.g. "F1-S01")
        -DateTime entryTime %% Timestamp recorded at entry gate
        -DateTime exitTime %% Timestamp recorded at exit gate (null while parked)
        -Decimal fee %% Calculated parking fee at exit
        -TicketStatus status %% From TicketStatus enum (ACTIVE, PAID, COMPLETED)
        +closeTicket(DateTime, Decimal, String) void
        +attachPayment(Payment) void
    }

    %% Created at Check-Out to settle a Ticket.
    class Payment {
        -String paymentId %% Auto-generated payment ID, e.g. "PAY-101"
        -String ticketId %% Comes from Ticket.ticketId above
        -Decimal amount %% Matches Ticket.fee
        -PaymentMethod paymentMethod %% From PaymentMethod enum (CASH, CARD, UPI)
        -PaymentStatus status %% From PaymentStatus enum (SUCCESS, FAILED, PENDING)
        -String transactionRef %% Auto-generated gateway reference ID
    }

    %% ========================================================================
    %% 6. STRATEGY INTERFACES (Pluggable algorithms for Allocation & Pricing)
    %% ========================================================================
    %% Contract for spot-finding algorithms (depends on Floor and Vehicle).
    class IAllocationStrategy {
        <<interface>>
        +findSpot(List~Floor~, Vehicle) ParkingSpot
    }

    class NearestSpotStrategy {
        +findSpot(List~Floor~, Vehicle) ParkingSpot
    }

    class BestFitStrategy {
        +findSpot(List~Floor~, Vehicle) ParkingSpot
    }

    %% "<|.." means "implements interface"
    IAllocationStrategy <|.. NearestSpotStrategy : implements
    IAllocationStrategy <|.. BestFitStrategy : implements

    %% Contract for fee calculation algorithms (depends on Ticket).
    class IPricingStrategy {
        <<interface>>
        +calculateFee(Ticket, DateTime, Int) FeeCalculationResult
    }

    class HourlyPricingStrategy {
        +calculateFee(Ticket, DateTime, Int) FeeCalculationResult
    }

    class DynamicPricingStrategy {
        +calculateFee(Ticket, DateTime, Int) FeeCalculationResult
    }

    IPricingStrategy <|.. HourlyPricingStrategy : implements
    HourlyPricingStrategy <|-- DynamicPricingStrategy : extends

    %% ========================================================================
    %% 7. STRUCTURAL RELATIONSHIPS (Composition & Aggregation)
    %% ========================================================================
    %% "*--" = Composition (owns lifecycle), "o--" = Aggregation (references)
    Floor "1" *-- "*" ParkingSpot : contains
    Floor "1" *-- "1" DisplayBoard : owns
    ParkingSpot "1" o-- "0..1" Vehicle : parks
    Ticket "1" o-- "1" Payment : settled by
```

---

### Class-by-Class Guide (Sequential, Dependency Order)

> **How to read this section:** Classes are explained in **dependency order**—meaning any prerequisite (like `Vehicle` or `Floor`) is introduced *before* the classes that use it (like `ParkingSpot` or `Ticket`).

#### 1. `Vehicle` (Abstract Base Class) & Its Subclasses
- **Purpose:** Represents any vehicle entering the parking lot. `Vehicle` is **abstract** (a template you cannot instantiate directly). Instead, four concrete classes **extend (inherit from)** `Vehicle`:
  - `Motorcycle` (automatically sets type to `VehicleType.MOTORCYCLE`)
  - `Car` (automatically sets type to `VehicleType.CAR`)
  - `Bus` (automatically sets type to `VehicleType.BUS`)
  - `ElectricCar` (automatically sets type to `VehicleType.ELECTRIC`)
- **Fields:**
  | Field | Type | Purpose & Example |
  | :--- | :--- | :--- |
  | `licensePlate` | `string` | Unique vehicle registration number, normalized to uppercase (e.g., `"KA-01-AB-1234"`). |
  | `type` | `VehicleType` | Enum identifying the vehicle category (e.g., `VehicleType.CAR`). |
- **Key Methods:**
  - `getPreferredSpotTypes()`: Each subclass defines which `SpotType`s it can park in (for example, `Car` returns `['MEDIUM', 'LARGE']`, while `Bus` returns only `['LARGE']`).

#### 2. `DisplayBoard` (Prerequisite for `Floor`)
- **Purpose:** A digital status board (using the **Observer Pattern**) that shows drivers how many spots are free on a floor (or across the whole lot) in real time.
- **Fields:**
  | Field | Type | Purpose & Example |
  | :--- | :--- | :--- |
  | `id` | `string` | Unique identifier for the display board (e.g., `"DISPLAY-F1"` for Floor 1). |
  | `floorNumber` | `number \| null` | Which floor this board monitors (`1` for Floor 1, or `null` for the main entrance master board). |
  | `totalSpots` | `number` | Total number of spots on that floor (e.g., `20`). |
  | `occupiedSpots` | `number` | How many spots are currently taken (e.g., `12`). |
  | `availableCounts` | `Record<SpotType, number>` | Free count broken down by spot type (e.g., `{ SMALL: 3, MEDIUM: 4, LARGE: 1, ELECTRIC: 0 }`). |
- **Key Methods:**
  - `update(spots)`: Recalculates `totalSpots`, `occupiedSpots`, and `availableCounts` whenever a spot is occupied or vacated.

#### 3. `Floor` (Prerequisite for `ParkingSpot`)
- **Purpose:** Represents one physical level of the parking garage. **Why it comes before `ParkingSpot`:** A `ParkingSpot` belongs to a floor and needs a `floorNumber`. `Floor` owns its collection of spots and its `DisplayBoard`.
- **Fields:**
  | Field | Type | Purpose & Example |
  | :--- | :--- | :--- |
  | `floorNumber` | `number` | Numeric level of the garage (`1` = Ground/1st Floor, `2` = 2nd Floor). |
  | `name` | `string` | Human-readable label (e.g., `"Floor 1"` or `"Ground Level"`). |
  | `spots` | `Map<string, ParkingSpot>` | Fast lookup table mapping each `spotId` (e.g., `"F1-S01"`) to its `ParkingSpot` object. |
  | `displayBoard` | `DisplayBoard` | The floor's own display board, automatically created as `DISPLAY-F{floorNumber}`. |
- **Key Methods:**
  - `addSpot(parkingSpot)`: Registers a new `ParkingSpot` onto this floor and immediately updates `displayBoard`.
  - `getAvailableSpots()`: Returns all unoccupied spots on this floor.
  - `notifyDisplayBoard()`: Pushes the latest spot list to `displayBoard.update(...)` so counts stay real-time.

#### 4. `ParkingSpot` (Depends on `Floor`, `SpotType`, and `Vehicle`)
- **Purpose:** Represents one individual physical parking slot on a `Floor` where a single `Vehicle` can park.
- **Fields:**
  | Field | Type | Purpose & Example |
  | :--- | :--- | :--- |
  | `id` | `string` | Unique slot ID combining floor and spot number (e.g., `"F1-S01"`). |
  | `floorNumber` | `number` | The floor this spot belongs to (matches `Floor.floorNumber`, e.g., `1`). |
  | `spotNumber` | `number` | Sequential slot number on that floor (e.g., `1`, `2`, `3`). |
  | `spotType` | `SpotType` | Size/type of the slot (e.g., `SpotType.MEDIUM`). |
  | `distanceFromEntry` | `number` | Walking distance score from the entrance barrier (lower = closer, e.g., `10`). |
  | `isOccupied` | `boolean` | `false` when free, `true` when a vehicle is parked here. |
  | `currentVehicle` | `Vehicle \| null` | Reference to the `Vehicle` currently parked here, or `null` if empty. |
  | `occupiedSince` | `Date \| null` | Timestamp of when the current vehicle parked here, or `null` if empty. |
- **Key Methods:**
  - `canFitVehicle(vehicle)`: Returns `true` only if the spot is free (`!isOccupied`) and `spotType` is compatible with `vehicle.getType()`.
  - `assignVehicle(vehicle)`: Marks `isOccupied = true`, stores `currentVehicle`, and sets `occupiedSince`.
  - `vacate()`: Clears the spot (`isOccupied = false`, `currentVehicle = null`) and returns the departing `Vehicle`.

#### 5. `Ticket` (Depends on `Vehicle` and `ParkingSpot`)
- **Purpose:** Created when a `Vehicle` checks in and assigned a `ParkingSpot`. It records *who* parked, *where* they parked, and *when* they entered/exited.
- **Fields:**
  | Field | Type | Purpose & Example |
  | :--- | :--- | :--- |
  | `ticketId` | `string` | Unique ticket identifier (e.g., `"TKT-1700001-001"`). |
  | `licensePlate` | `string` | Copied from `vehicle.getLicensePlate()` (e.g., `"KA-01-AB-1234"`). |
  | `vehicleType` | `VehicleType` | Vehicle type at check-in (used later to look up hourly rate). |
  | `spotId` / `floorNumber` / `spotNumber` | `string` / `number` | Exact spot assigned to the driver (e.g., `"F1-S04"`, Floor `1`, Spot `4`). |
  | `entryGateId` / `exitGateId` | `string` / `string \| null` | Which gate the vehicle entered (`"ENTRY-GATE-1"`) and exited (`"EXIT-GATE-1"`). |
  | `entryTime` / `exitTime` | `Date` / `Date \| null` | Check-in and check-out timestamps used to compute duration. |
  | `fee` | `number` | Final calculated parking fee in currency units (e.g., `40.00`). |
  | `status` | `TicketStatus` | Starts as `ACTIVE`, becomes `COMPLETED` after checkout. |
  | `payment` | `Payment \| null` | Links to the `Payment` receipt once paid. |

#### 6. `Payment` (Depends on `Ticket`)
- **Purpose:** Records the financial transaction settling a `Ticket` at checkout.
- **Fields:**
  | Field | Type | Purpose & Example |
  | :--- | :--- | :--- |
  | `paymentId` | `string` | Unique payment record ID (e.g., `"PAY-101"`). |
  | `ticketId` | `string` | Links back to the `Ticket` being paid. |
  | `amount` | `number` | Amount charged (e.g., `40.00`). |
  | `paymentMethod` | `PaymentMethod` | `CASH`, `CARD`, or `UPI`. |
  | `status` | `PaymentStatus` | `SUCCESS`, `FAILED`, or `PENDING`. |
  | `transactionRef` | `string` | Auto-generated gateway reference (e.g., `"TXN-1700005-482"`). |

#### 7. Strategy Interfaces (`IAllocationStrategy` & `IPricingStrategy`)
- **Purpose:** An **interface** is a contract that defines *what* a class must do without locking in *how* it does it.
  - `IAllocationStrategy`: Requires a `findSpot(floors, vehicle)` method. `NearestSpotStrategy` and `BestFitStrategy` both implement this, so you can swap them without changing `AllocationService`.
  - `IPricingStrategy`: Requires a `calculateFee(ticket, exitTime, occupancyRate)` method. `HourlyPricingStrategy` and `DynamicPricingStrategy` implement this so pricing rules can evolve independently.

---

### Vehicle Check-In Flow

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant Gate as Entry Gate
    participant Service as ParkingLotService
    participant Mutex as ConcurrencyManager
    participant Alloc as AllocationService
    participant Spot as ParkingSpot
    participant DB as DisplayBoard

    Driver->>Gate: Vehicle arrives (LicensePlate, VehicleType)
    Gate->>Service: processEntry(plate, type, gateId)
    Service->>Mutex: withAllocationLock()
    activate Mutex
    Mutex->>Alloc: allocateSpot(floors, vehicle)
    Alloc->>Spot: canFitVehicle(vehicle)
    Alloc->>Spot: assignVehicle(vehicle)
    Alloc->>DB: notifyDisplayBoard()
    Alloc-->>Service: allocatedSpot
    deactivate Mutex
    Service->>Service: create Ticket(ticketId, vehicle, spot, entryTime)
    Service-->>Gate: return Ticket
    Gate->>Gate: openBarrier()
    Gate-->>Driver: Issue Ticket & Barrier Opens
```

**Plain-English Walkthrough (Example):**
1. A Car with plate `"KA-01-AB-1234"` arrives at `ENTRY-GATE-1`.
2. `ParkingLotService` asks `ConcurrencyManager` for an exclusive lock (`withAllocationLock`) so two gates cannot grab the same spot simultaneously.
3. `AllocationService` checks available spots using the active strategy (`NearestSpotStrategy` or `BestFitStrategy`), finds `"F1-S04"` via `canFitVehicle()`, and marks it occupied with `assignVehicle()`.
4. `Floor` notifies its `DisplayBoard` so the free-spot counter drops by 1 immediately.
5. The lock is released, a `Ticket` (`status: ACTIVE`) is created and returned, and the entry barrier opens.

---

### Vehicle Check-Out Flow

```mermaid
sequenceDiagram
    autonumber
    actor Driver
    participant Gate as Exit Gate
    participant Service as ParkingLotService
    participant Pricing as FeeCalculationService
    participant Alloc as AllocationService
    participant Spot as ParkingSpot

    Driver->>Gate: Present Ticket ID
    Gate->>Service: processExit(ticketId, paymentMethod, gateId)
    Service->>Pricing: calculate(ticket, exitTime, occupancyRate)
    Pricing-->>Service: feeDetails (baseFee + surge)
    Service->>Service: Create Payment(amount, method, SUCCESS)
    Service->>Alloc: releaseSpot(spotId)
    Alloc->>Spot: vacate()
    Service->>Service: closeTicket()
    Service-->>Gate: Return Receipt & Payment Confirmation
    Gate->>Gate: openBarrier()
    Gate-->>Driver: Barrier Opens (Checkout Complete)
```

**Plain-English Walkthrough (Example):**
1. The driver presents their `ticketId` at `EXIT-GATE-1` and chooses `CARD`.
2. `FeeCalculationService` compares `entryTime` and `exitTime` (plus current lot occupancy) to compute the total fee.
3. A `Payment` record (`status: SUCCESS`) is created and attached to the ticket.
4. `AllocationService` calls `spot.vacate()` on `"F1-S04"`, making it available again and updating the `DisplayBoard`.
5. The ticket is closed (`status: COMPLETED`) and the exit barrier opens.

---

### Database Entity-Relationship (ER) Diagram

```mermaid
erDiagram
    PARKING_LOT ||--o{ FLOOR : contains
    FLOOR ||--o{ PARKING_SPOT : has
    PARKING_LOT ||--o{ GATE : has
    PARKING_SPOT ||--o{ TICKET : assigned_to
    VEHICLE ||--o{ TICKET : creates
    TICKET ||--o| PAYMENT : settles

    PARKING_LOT {
        varchar id PK
        varchar name
        int total_floors
    }

    FLOOR {
        varchar id PK
        varchar parking_lot_id FK
        int floor_number
        varchar name
    }

    PARKING_SPOT {
        varchar id PK
        varchar floor_id FK
        int spot_number
        varchar spot_type
        int distance_score
        boolean is_occupied
        int version
    }

    VEHICLE {
        varchar license_plate PK
        varchar vehicle_type
        varchar owner_name
        varchar contact_number
    }

    GATE {
        varchar id PK
        varchar parking_lot_id FK
        varchar gate_name
        varchar gate_type
    }

    TICKET {
        varchar ticket_id PK
        varchar license_plate FK
        varchar spot_id FK
        varchar entry_gate_id FK
        varchar exit_gate_id FK
        timestamp entry_time
        timestamp exit_time
        decimal fee_amount
        varchar status
    }

    PAYMENT {
        varchar payment_id PK
        varchar ticket_id FK
        decimal amount
        varchar payment_method
        varchar transaction_ref
        varchar status
        timestamp payment_time
    }
```

> **How to read the ER Diagram:** `PK` = **Primary Key** (uniquely identifies each row), `FK` = **Foreign Key** (links a row to another table's Primary Key). For example, every `PARKING_SPOT` has a `floor_id` FK pointing to its parent `FLOOR`, and every `TICKET` links a `VEHICLE` (`license_plate`) to a `PARKING_SPOT` (`spot_id`).

---

## 🧠 Spot Allocation Algorithm

1. **Nearest Spot Strategy (`NearestSpotStrategy`)**:
   - Searches floors starting from Floor 1 upwards.
   - Evaluates each spot's distance weight:
     $$\text{distanceWeight} = (\text{floorNumber} \times 100) + (\text{spotNumber} \times 5)$$
   - Identifies candidate spots compatible with the vehicle size via `spot.canFitVehicle(vehicle)`.
   - Returns the spot minimizing walking distance to entry.

2. **Best Fit Strategy (`BestFitStrategy`)**:
   - Eliminates resource starvation (e.g. a motorcycle parking in an oversized bus spot).
   - Priority matching order:
     - `MOTORCYCLE`: `SMALL` $\rightarrow$ `MEDIUM` $\rightarrow$ `LARGE`
     - `CAR`: `MEDIUM` $\rightarrow$ `LARGE`
     - `BUS`: `LARGE`
     - `ELECTRIC`: `ELECTRIC` $\rightarrow$ `MEDIUM` $\rightarrow$ `LARGE`
   - Selects the smallest compatible spot tier, breaking internal ties by distance.

---

## 💰 Fee Calculation & Dynamic Pricing

- **Grace Period**: If parking duration $\le 15$ minutes, fee is **\$0.00**.
- **Standard Base Hourly Rates**:
  - `MOTORCYCLE`: **\$10.00** / hour
  - `CAR`: **\$20.00** / hour
  - `ELECTRIC`: **\$25.00** / hour (includes charging station power)
  - `BUS`: **\$50.00** / hour
- **Billable Hours**: Partial hours are rounded up ($\lceil \text{minutes} / 60 \rceil$).
- **Dynamic Surge Multiplier**:
  $$\text{Multiplier} = \begin{cases} 2.0\times & \text{if Occupancy} \ge 95\% \\ 1.5\times & \text{if Occupancy} \ge 80\% \\ 1.0\times & \text{otherwise} \end{cases}$$
  $$\text{Total Fee} = \lceil \text{Billable Hours} \times \text{Hourly Rate} \times \text{Multiplier} \rceil$$

**Worked Example:**
- A `CAR` (`$20/hr`) parks for **1 hour 20 minutes** (80 minutes) when the lot is **85% full** (1.5x surge).
- Billable hours = $\lceil 80 / 60 \rceil = 2$ hours.
- Total Fee = $2 \times \$20 \times 1.5 = \mathbf{\$60.00}$.
- If the same car had exited in **10 minutes** ($\le 15$ min grace period), the fee would be **\$0.00**.

---

## 🔒 Concurrency & Race Condition Handling

When multiple vehicles arrive at simultaneous entrance gates (e.g. Gate 1 and Gate 2) within the same millisecond:
- Without concurrency protection, two incoming cars would read the same available spot as free and receive duplicate tickets for the same physical slot.
- **Solution**: The `ConcurrencyManager` introduces an asynchronous Mutex mechanism around the allocation critical section:
  ```typescript
  await concurrencyManager.withAllocationLock(async () => {
    const spot = allocationService.allocateSpot(floors, vehicle);
    spot.assignVehicle(vehicle);
    // Spot is marked occupied atomically before next queued request evaluates availability
  });
  ```
- **Verification**: Verified under heavy multi-threading simulation (`tests/concurrency/concurrency.test.ts`), confirming **100% unique spot assignments** and zero duplicate bookings.

---

## 🗄️ Database Schema DDL

The complete relational database DDL with foreign keys, indexes, and constraints is provided in [`db/schema.sql`](db/schema.sql).

Highlights:
- **`parking_spots`**: Indexed on `(floor_id, spot_type, is_occupied)` for $O(1)$ filtered spot lookup.
- **`tickets`**: Indexed on active status `status = 'ACTIVE'` and `license_plate`.
- **Optimistic Locking**: `version INT DEFAULT 1` column on spots for high-throughput distributed database replication.

---

## 📁 Project Structure (TypeScript)

```
smart-parking-lot-system-bhaskarreddydn/
├── db/
│   └── schema.sql                     # Relational database DDL, indexes, seed data
├── src/
│   ├── config/
│   │   └── pricingConfig.ts           # Rates, grace periods, surge rules
│   ├── factories/
│   │   ├── SpotFactory.ts             # Factory Pattern: creates ParkingSpots
│   │   └── VehicleFactory.ts          # Factory Pattern: creates Vehicles
│   ├── models/
│   │   ├── DisplayBoard.ts            # Observer Pattern: real-time counts
│   │   ├── Floor.ts                   # Floor aggregate managing spots
│   │   ├── Gate.ts                    # Entry & Exit gate models
│   │   ├── ParkingSpot.ts             # Spot model & compatibility logic
│   │   ├── Payment.ts                 # Payment transaction model
│   │   ├── Ticket.ts                  # Ticket lifecycle model
│   │   └── Vehicle.ts                 # Motorcycle, Car, Bus, ElectricCar
│   ├── services/
│   │   ├── AllocationService.ts       # Spot search & reservation logic
│   │   ├── ConcurrencyManager.ts      # Mutex locks preventing race conditions
│   │   ├── FeeCalculationService.ts   # Dynamic fee calculation orchestrator
│   │   └── ParkingLotService.ts       # Singleton facade & root aggregate
│   └── strategies/
│       ├── allocation/                # Strategy Pattern: Spot Allocation
│       │   ├── AllocationStrategy.ts
│       │   ├── BestFitStrategy.ts
│       │   └── NearestSpotStrategy.ts
│       └── pricing/                   # Strategy Pattern: Fee Calculation
│           ├── DynamicPricingStrategy.ts
│           ├── HourlyPricingStrategy.ts
│           └── PricingStrategy.ts
├── tests/
│   ├── concurrency/
│   │   └── concurrency.test.ts        # High-traffic race condition stress tests
│   └── unit/
│       ├── allocation.test.ts         # Strategy pattern allocation tests
│       ├── models.test.ts             # Domain models unit tests
│       └── pricing.test.ts            # Fee calculation & surge tests
├── main.ts                            # Interactive TypeScript LLD Driver Simulation
├── tsconfig.json                      # Strict TypeScript compiler options
├── package.json                       # Scripts and project metadata
└── README.md                          # Comprehensive documentation & architecture guide
```

---

## 🚀 How to Run the Simulation (`main.ts`)

Run the TypeScript driver program directly using `tsx`:

```bash
npm start
```
*(or `npx tsx main.ts`)*

To compile the TypeScript project to JavaScript:
```bash
npm run build
```

### What `main.ts` demonstrates:
1. **Floor & Spot Hierarchy Setup**: Initializes 3 floors with small, medium, large, and electric spots.
2. **Vehicle Entry & Strategy Allocation**: Parks a Motorcycle, Car, Bus, and EV using the `NearestSpotStrategy`.
3. **Display Board Updates**: Verifies real-time count changes via the Observer pattern.
4. **Concurrency Stress Test**: Dispatches 10 simultaneous vehicle arrivals across Gate 1 and Gate 2 at the exact same millisecond, verifying zero double-booking.
5. **Fee Calculation & Checkout**: Demonstrates Grace Period (\$0 fee), standard hourly rates, and heavy vehicle pricing.

---

## 🧪 Running the Test Suite

The test suite runs using Node.js's native test runner with `tsx`:

```bash
# Run all tests (unit + concurrency)
npm test

# Run only concurrency stress tests
npm run test:concurrency

# Run unit tests
npm run test:unit
```

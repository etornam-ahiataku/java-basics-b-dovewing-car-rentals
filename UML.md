# UML Class Diagrams

Mermaid class diagrams for the original code and updated/rebuild code.

## 1. Inherited design — original program

```mermaid
classDiagram
    class RentalTracker {
        +main(String[] args) void
    }
    class Depot {
        +String name
        +List~Vehicle~ vehicles
        +List~Renter~ renters
        -List~Rental~ rentals
        +addVehicle(Vehicle) void
        +addRenter(Renter) void
        +rent(Renter, Vehicle, int) void
        +returnVehicle(Vehicle) void
        +getRentals() List~Rental~
        +printReport() void
    }
    class Vehicle {
        +String model
        +String reg
        +double dailyRate
        +double deposit
        +String category
        +String status
        +int id
    }
    class Renter {
        +String name
        +String kind
        +int id
        +List~String~ history
    }
    class Rental {
        +int id
        +String renterName
        +String vehicleReg
        +int days
        +double cost
        +double deposit
        +String status
    }
    RentalTracker --> Depot : starts the program
    Depot "1" o-- "many" Vehicle : keeps the fleet
    Depot "1" o-- "many" Renter : keeps customers
    Depot "1" o-- "many" Rental : keeps rental records
    Rental ..> Vehicle : stores registration text
    Rental ..> Renter : stores name text
```

### What is difficult about the original design?

Most of the work is placed inside `Depot`. Many fields are public, and `Rental` only stores a vehicle registration and renter name as text. The program also does not stop someone from renting a vehicle that is already out.

## 2. New design - Updated program

```mermaid
classDiagram
    class RentalTracker {
        +main(String[] args)$ void
    }
    class RentalTrackerDemo {
        ~run() void
    }
    class RentalReporter {
        ~printRental(Rental) void
        ~printReturn(Vehicle) void
        ~printRentalDeclined(IllegalStateException) void
        ~printDepotReport(Depot) void
        ~printRentalHistory(Renter) void
    }
    class Depot {
        -String name
        -List~Vehicle~ vehicles
        -List~Renter~ renters
        -List~Rental~ rentals
        +addVehicle(Vehicle) void
        +addRenter(Renter) void
        +rent(Renter, Vehicle, int) Rental
        +returnVehicle(Vehicle) void
        +getVehicles() List~Vehicle~
        +getRentals() List~Rental~
    }
    class Vehicle {
        -int id
        -String model
        -String registration
        -double dailyRate
        -double deposit
        -VehicleCategory category
        -VehicleStatus status
        +calculateDeposit(Renter) double
        ~markRented() void
        ~markAvailable() void
        +getStatus() VehicleStatus
    }
    class CommercialVan
    class Renter {
        -int id
        -String name
        -RenterType renterType
        -List~Rental~ history
        ~addRentalToHistory(Rental) void
        +getHistory() List~Rental~
    }
    class Rental {
        -int id
        -Renter renter
        -Vehicle vehicle
        -int days
        -double cost
        -double deposit
        -RentalStatus status
        ~markReturned() void
    }
    class VehicleCategory {
        <<enumeration>>
        ECONOMY
        PREMIUM
        COMMERCIAL_VAN
        +calculateDeposit(Renter, double) double
    }
    class VehicleStatus {
        <<enumeration>>
        AVAILABLE
        RENTED
    }
    class RenterType {
        <<enumeration>>
        CASUAL
        MEMBER
    }
    class RentalStatus {
        <<enumeration>>
        ACTIVE
        RETURNED
    }

    RentalTracker --> RentalTrackerDemo : starts
    RentalTrackerDemo --> Depot : drives scenario
    RentalTrackerDemo --> RentalReporter : prints results
    Depot "1" o-- "many" Vehicle : manages
    Depot "1" o-- "many" Renter : manages
    Depot "1" o-- "many" Rental : records
    Vehicle <|-- CommercialVan : extends
    Vehicle --> VehicleCategory : deposit policy
    Vehicle --> VehicleStatus
    Renter --> RenterType
    Rental --> RentalStatus
    Rental --> Vehicle : rented vehicle
    Rental --> Renter : customer
    Renter "1" --> "many" Rental : rental history
```

`~` marks package-private members. Status changes (`markRented`, `markAvailable`, `markReturned`) are package-private, so only `Depot` can move a vehicle between `AVAILABLE` and `RENTED`.

### What each class does

| Class | Responsibility |
|---|---|
| `RentalTracker` | Program entry point; only starts the demo. |
| `RentalTrackerDemo` | Builds the example day by calling `Depot` methods. |
| `RentalReporter` | Formats rentals, returns, declines and the end-of-day report for the console. |
| `Depot` | Adds vehicles and renters and is the only place that rents and returns vehicles. |
| `Vehicle` | Stores vehicle details and asks its `VehicleCategory` for the deposit. |
| `CommercialVan` | A van whose category is `COMMERCIAL_VAN`. |
| `VehicleCategory` | Owns each category's deposit policy, including the member waiver. |
| `Renter` | Stores customer details, membership type and rental history. |
| `Rental` | Stores the details and status of one rental. |

## 3. Design notes and conclusion

- The main fix is in `Depot.rent()`: it checks that the vehicle is available before saving a rental. It also checks that the renter and vehicle have been added to the depot and that the number of days is positive. `Rental` repeats the day and availability checks so a record can never be built for an unavailable vehicle.
- Deposit rules live on `VehicleCategory`, not on `Vehicle`. Changing the premium rule cannot affect economy cars, and a new category only needs a new enum constant.
- The extra feature is customer rental history. `Renter` stores the actual `Rental` objects, so returned rentals remain available for a later customer enquiry.
- Console output is in `RentalReporter`, and the example scenario is in `RentalTrackerDemo`, so the domain classes do not print anything.

#### Note for Commercial Vans

The business has not supplied a specific van deposit rule. The working assumption is that the van's configured deposit is charged to every renter, with no member waiver (`COMMERCIAL_VAN(false)` in `VehicleCategory`). If the business confirms a different rule, only that enum constant needs to change.

**Conclusion:** the rebuild prevents the main booking mistake in the original. Each class has a clear job, and deposit rules have one place to change.

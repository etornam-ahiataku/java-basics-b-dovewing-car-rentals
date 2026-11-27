# Dovewing Car Rentals — Rental Tracker

A Java rebuild of the Dovewing Car Rental Tracker. It keeps the original business behaviour while making the model safer and easier to extend: a vehicle can never be both available and rented, and each vehicle category owns its own deposit rule.

## Documentation

- [DIAGNOSIS.md](DIAGNOSIS.md) — findings about the inherited code, ranked by severity.
- [UML.md](UML.md) — class diagrams for the original and rebuilt designs, plus the design notes.
- [Design notes](#design-notes) below — rules, fixes, added feature and the commercial van assumption.

## Requirements

- Java JDK 21 or newer (the Maven build targets release 21)
- Maven (optional)

## Project layout

```text
dovewing-car-rentals/
  DIAGNOSIS.md
  UML.md
  README.md
  pom.xml
  src/
    main/java/com/dovewing/rentaltracker/
      RentalTracker.java        entry point
      RentalTrackerDemo.java    example day, built on Depot methods
      RentalReporter.java       console output
      Depot.java                renting, returning, fleet and renters
      Vehicle.java
      CommercialVan.java
      Renter.java
      Rental.java
      VehicleCategory.java      per-category deposit policy
      VehicleStatus.java
      RenterType.java
      RentalStatus.java
    test/java/com/dovewing/rentaltracker/
      RentalTrackerTest.java
```

All classes are in the `com.dovewing.rentaltracker` package.

## Run the program

The main class is `com.dovewing.rentaltracker.RentalTracker`.

With the JDK only:

```bash
javac -d out src/main/java/com/dovewing/rentaltracker/*.java
java -cp out com.dovewing.rentaltracker.RentalTracker
```

With Maven:

```bash
mvn compile
java -cp target/classes com.dovewing.rentaltracker.RentalTracker
```

The demo rents the Vitz and the Prado, returns the Prado, and shows that a second rental of the Vitz is declined. It then prints the end-of-day report and Ama's rental history.

## Run the tests

The tests are plain Java and need no test framework:

```bash
javac -d out src/main/java/com/dovewing/rentaltracker/*.java src/test/java/com/dovewing/rentaltracker/RentalTrackerTest.java
java -cp out com.dovewing.rentaltracker.RentalTrackerTest
```

The last line of output should be:

```text
All simple tests passed.
```

The tests cover the available-or-rented invariant across a full rent/return cycle, the member deposit waiver for economy and premium cars, the van deposit, input validation, and an end-to-end run of the demo.

## Design notes

### Original rules (kept)

- Rental cost is the daily rate multiplied by the number of days.
- Casual renters pay the vehicle's listed deposit.
- Members pay no deposit on economy and premium cars.
- Returning a vehicle makes it available again.
- The end-of-day report shows the fleet and any active rentals.

### Fixes

- A vehicle that is already rented cannot be rented again. Only `Depot` can change a vehicle's status, because `markRented` and `markAvailable` are package-private.
- Rental days must be greater than zero, and the renter and vehicle must belong to the depot.
- Category, status and renter type are enums, so invalid values cannot be created.
- Deposit rules live on `VehicleCategory`, so changing one category cannot break another.
- Fields are private; lists are returned as copies.
- Console output is in `RentalReporter` and the example day is in `RentalTrackerDemo`, so the domain classes do not print.
- IDs come from per-class counters that are unique within one running program and restart on every launch.

### Added feature

Customer rental history: each `Renter` keeps its `Rental` records, including returned ones, so the front desk can answer questions about past rentals.

### Commercial van rule

The business has not yet confirmed the van deposit rule. The current assumption is that the van's configured deposit is charged to every renter, with no member waiver. It is set in `VehicleCategory.COMMERCIAL_VAN` and is the only place to change once the rule is confirmed.

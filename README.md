# Flight Booking Console Application

This Java practice project models flights and bookings through a console workflow. `ReservationApp` wires the controller and service layers to file-backed DAOs. Jackson provides the data serialization used by the local file adapters.

## Build and run

Use JDK 19 and Maven. Run from the repository root:

```bash
mvn test
mvn package dependency:build-classpath -Dmdep.outputFile=target/classpath.txt
java -cp "target/classes:$(cat target/classpath.txt)" az.edu.turing.ReservationApp
```

The console entry point seeds sample records and uses repository-local data files. Run it in a disposable checkout if you want to preserve the checked-in sample data.

## Project layout

- `controller` and `service` coordinate flight and booking operations.
- `dao` defines persistence interfaces and contains file-backed implementations.
- `entity` and `model` contain domain records and DTOs.
- `src/test/` contains the test sources.

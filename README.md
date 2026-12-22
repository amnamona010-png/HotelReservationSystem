# Hotel Reservation System

A desktop application built in Java with Swing for the Software Engineering course project.
It manages hotel room reservations and demonstrates five design patterns from the course syllabus.

---

## Overview

The application lets a hotel receptionist see the available rooms, book a room for a guest,
attach optional extras to a reservation, cancel a reservation, and duplicate an existing one.

Room types and nightly prices:

| Room type | Price per night |
|-----------|-----------------|
| Standard  | 800 EGP         |
| Deluxe    | 1400 EGP        |
| Suite     | 2500 EGP        |

Optional extras, added on top of the room price:

| Extra             | Price   |
|-------------------|---------|
| Breakfast         | 200 EGP |
| Spa               | 400 EGP |
| Airport transfer  | 250 EGP |

> Adjust the prices above if they differ in the final code.

---

## Features

- Browse all rooms and their current availability
- Create a reservation for a guest (guest details, room, check-in / check-out dates)
- Add one or more extras to a reservation, with the total price recalculated
- Cancel an existing reservation
- Duplicate an existing reservation as a starting point for a new one
- Event log that records every booking, cancellation and duplication

---

## Technology

- Java (JDK 8+)
- Swing for the user interface
- Apache Ant project built with NetBeans

---

## Project structure

```
src/
  hotel/model/            Domain entities: Room and its types, Guest, Reservation, ReservationStatus
  hotel/patterns/         One package per design pattern
    singleton/            HotelDatabase
    factory/              RoomFactory
    prototype/            Copy support on Guest and Reservation
    observer/             Event log subject and observers
    decorator/            Room decorator and the concrete extras
  hotel/service/          ReservationService - the business logic layer
  hotel/ui/               MainFrame and Main (Swing)
```

---

## How to run

**From NetBeans**

1. Open the project folder in NetBeans (`File > Open Project`).
2. Right-click the project and choose **Run**.

**From the command line**

```bash
ant clean jar
java -jar dist/HotelReservationSystem.jar
```

---

## Design patterns

Five patterns are used. For each one: what it is, where it lives, and why it was needed.

### 1. Singleton - `HotelDatabase`

**Where:** `hotel/patterns/singleton/HotelDatabase.java`

**What:** guarantees that only one instance of the class exists, and provides a single global point of access to it.

**Why:** the hotel data (rooms and reservations) must exist exactly once. If every screen created its own
database object, each screen would see a different set of reservations and the application would be
inconsistent. `HotelDatabase` keeps a `private static` instance, a `private` constructor so no other class
can call `new`, and a `public static getInstance()` method that always returns that same instance.

### 2. Factory - `RoomFactory`

**Where:** `hotel/patterns/factory/RoomFactory.java`

**What:** centralises object creation, so client code asks for a room by type without knowing which concrete class to instantiate.

**Why:** creating a room requires deciding between `StandardRoom`, `DeluxeRoom` and `SuiteRoom`. Without a
factory, that decision would be repeated as an `if/else` chain in every place that needs a room. With the
factory the decision lives in one method, and adding a new room type means adding one class and one line,
without touching the rest of the application.

### 3. Prototype - `copy()` on `Guest` and `Reservation`

**Where:** `hotel/patterns/prototype/` and the `copy()` methods on the model classes

**What:** creates a new object by copying an existing one instead of building it from scratch.

**Why:** a reservation holds a guest, a room, dates, extras and a status. Rebuilding that by hand is
error-prone; copying it and changing only the dates is fast and safe. This is what the **Duplicate**
button in the UI uses. `Guest` also provides its own `copy()` so the duplicated reservation does not share
a mutable guest object with the original (a deep copy rather than a shallow one).

### 4. Observer - event log

**Where:** `hotel/patterns/observer/`

**What:** when something happens, every registered observer is notified automatically.

**Why:** the reservation logic should not know who is interested in what it does. The subject keeps a list
of observers; after a booking or a cancellation it calls `notifyObservers()`, and each observer's `update()`
appends the event to the log. Adding another listener later (a second log view, a statistics counter) needs
no change to `ReservationService` at all.

### 5. Decorator - room extras

**Where:** `hotel/patterns/decorator/` (`BreakfastExtra`, `SpaExtra`, `AirportTransferExtra`, `ExtraType`)

**What:** adds behaviour to an object by wrapping it, without modifying the original class.

**Why:** extras can be combined freely - breakfast and spa, spa and transfer, all three, or none. Modelling
that with inheritance would require a separate class for every combination. A decorator wraps a room, adds
its own price to `getPrice()`, and can be wrapped again, so any combination works with three small classes.

---

## SOLID principles

**Single Responsibility.** Each class has one reason to change. `Room` holds room data, `RoomFactory`
creates rooms, `ReservationService` applies the booking rules, `HotelDatabase` stores the data, and
`MainFrame` only handles the user interface. No class mixes storage, business rules and screen code.

**Open / Closed.** Classes are open for extension but closed for modification. A new room type is added by
writing a new class and registering it in `RoomFactory`; a new extra is added by writing a new decorator.
Neither requires editing the existing model or service classes.

**Liskov Substitution.** Every room subtype can be used wherever a `Room` is expected. The decorators also
return a `Room`, so a decorated room can be passed to any method that accepts a plain room and behaves the
same way, only with a higher price.

**Interface Segregation.** The abstractions are small and focused: the room abstraction only exposes what a
room must do (price, description, type), and the observer abstraction only exposes `update()`. No class is
forced to implement methods it does not use.

**Dependency Inversion.** High-level code depends on abstractions rather than concrete classes.
`ReservationService` works with the `Room` abstraction and with the `HotelDatabase` accessor, not with
`StandardRoom` or `SuiteRoom` directly, and the observer subject depends on an observer abstraction rather
than on the concrete log class.

---

## Team

| Member | Design pattern |
|--------|----------------|
| Amna Hazem | Singleton |
| Ahmed Mahmoud | Factory |
| Ahmed Hesham | Prototype |
| Omar | Observer |
| Shahd Moawad | Decorator |

> Replace the names above with the exact names used in the submission form.

---

## Notes

- Data is kept in memory; the project focuses on design patterns, so no external database is used.
- The event log is the quickest way to trace what the application did during a demo.

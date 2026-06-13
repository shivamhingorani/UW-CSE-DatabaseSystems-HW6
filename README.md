# HW6 — Flight Booking Application (JDBC)

**Course:** CSE 414: Introduction to Database Systems  
**Institution:** University of Washington  
**Language:** Java  
**Tools:** JDBC, Maven, Azure SQL Server

---

## Overview

A full command-line flight booking application backed by a real relational database. The application demonstrates programmatic SQL access from Java via JDBC and covers the practical challenges of multi-user database applications: transactions, concurrency control, and atomicity.

### Functionality

| Command | Description |
|---|---|
| `create <username> <password> <balance>` | Create a new user account |
| `login <username> <password>` | Authenticate and start a session |
| `search <origin> <dest> <direct> <day> <count>` | Search for flights (direct or one-stop) |
| `book <itinerary_id>` | Book an itinerary from search results |
| `pay <reservation_id>` | Pay for a reservation with account balance |
| `reservations` | List all reservations for the logged-in user |
| `cancel <reservation_id>` | Cancel a reservation and issue a refund |

### Technical Highlights

- JDBC `PreparedStatement` for all queries (prevents SQL injection)
- Transaction management (`setAutoCommit(false)`) with `SERIALIZABLE` isolation for booking/payment atomicity
- Retry logic for deadlock handling
- Maven build system (`pom.xml`)
- End-to-end test cases covering booking flows, capacity limits, and edge cases

---

## Repository Structure

```
HW6/
├── README.md       ← you are here
└── src/            ← private submodule (Java source, Maven build, SQL schema, test cases)
```

> **Academic integrity:** Source code is kept private to protect UW CSE 414 course materials. Contact me directly for access.

This is a test.

```mermaid
sequenceDiagram
    participant FooApp
    participant Alice
    participant Passcrow-Server-1
    participant Passcrow-Server-2
    Alice->>FooApp: Please enable recovery, using +1555123456 and alice@example.org
    Note right of FooApp: Creates Recovery Pack and Recovery Key Fragments
    FooApp->>Passcrow-Server-1: Please store this encrypted blob
    Passcrow-Server-1->>FooApp: Done, the ID is #1
    FooApp->>Passcrow-Server-2: Please store this encrypted blob
    Passcrow-Server-2->>FooApp: Done, the ID is #2
```
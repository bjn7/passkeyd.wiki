## Overview

Provides a D-Bus API for handling passkey authentication and registration requests between browsers and users.

## Interfaces

### `org.passkeyd.Manager`

**Methods:**

```text
Register()   -> ...
Unregister() -> ...
````

Signals:

```text
AssertionRequested(o path)
RegistrationRequested(o path)
RequestClosed(o path, s reason)
```

### `org.passkeyd.Assertion`
Methods:

```text
Read()             -> ...
KeepAlive()        -> ...
Authorize(u index) -> ...
Deny()             -> ...
```

### `org.passkeyd.Registration`

Methods:

```text
Read()      -> ...
KeepAlive() -> ...
Authorize() -> ...
Deny()      -> ...
```

## Permissions

| Method | Root privilege |
| --- | --- |
| `Manager.Register()` | No |
| `Manager.Unregister()` | No |
| `Assertion.Read()` | No |
| `Assertion.KeepAlive()` | No |
| `Assertion.Authorize(u index)` | Yes |
| `Assertion.Deny()` | No |
| `Registration.Read()` | No |
| `Registration.KeepAlive()` | No |
| `Registration.Authorize()` | No |
| `Registration.Deny()` | No |
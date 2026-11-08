## Overview

Provides a D-Bus API for handling passkey authentication and registration requests between browsers and users.

## Interfaces

### `org.passkeyd.Manager`

**Method:** **`ClaimNext`**

```text
ClaimNext() -> ...
```

**Signals:**

```text
AssertionRequested(o path)
RegistrationRequested(o path)
RequestClosed(o path, s reason)
```

### `org.passkeyd.Assertion`

- `Read() -> (s site, a(sss) accounts)`
- `Authorize(u index) -> ...`
- `Deny() → ...`

### `org.passkeyd.Registration`

- `Read() -> ...`
- `Authorize() -> ...`
- `Deny() -> ...`

## Permissions

| Method | Root privilege |
| --- | --- |
| `ClaimNext()` | No |
| `Assertion.Read()` | No |
| `Assertion.Authorize()` | Yes |
| `Assertion.Deny()` | No |
| `Registration.Read()` | No |
| `Registration.Authorize()` | No |
| `Registration.Deny()` | No |
# Passkey D-Bus Interface

## Overview

This interface provides an API for handling passkey authentication requests between browsers and users.

## Interface

### Signal: PasskeydInvocation

Emitted when a passkey authentication request is received.

**Signature:**

```text
PasskeydInvocation(u pd)
```

| Argument | Type | Description |
| --- | --- | --- |
| `pd` | `u` (uint32) | Passkey descriptor associated with invocation. |

### Method: claim

Claims ownership of a passkey invocation.

**Signature:**

```text
claim(u pd) → b success
```

| Argument | Type | Description |
| --- | --- | --- |
| `pd` | `u` (uint32) | Passkey descriptor. |
| `success` | `b` (boolean) | Whether the invocation was successfully claimed. |

**Permission:** No root privileges required.

### Method: read

Read the associated site domain and accounts.

**Signature:**

```text
read(u pd) → (s site, a(sss) accounts)
```

| Argument | Type | Description |
| --- | --- | --- |
| `pd` | `u` (uint32) | Passkey descriptor. |
| `site` | `s` (string) | site domain. |
| `accounts` | `a(sss)` | Array of available accounts. |

Each account contains:

| Member | Type | Description |
| --- | --- | --- |
| `name` | `s` (string) | display name (optional) |
| `username` | `s` (string) | username (optional) |
| `id` | `s` (string) | id |

**Permission:** No root privileges required.

### Method: authorize

Authorizes a passkey authentication request.

**Signature:**

```text
authorize(u pd, u index) → ()
```

| Argument | Type | Description |
| --- | --- | --- |
| `pd` | `u` (uint32) | Passkey descriptor. |
| `index` | `u` (uint32) | Zero-based index of the selected account in the array returned by `read`. |

**Permission:** Requires root privileges.

### Method: deny

Denies a passkey authentication request.

**Signature:**

```text
deny(u pd) → ()
```

| Argument | Type | Description |
| --- | --- | --- |
| `pd` | `u` (uint32) | Passkey descriptor to deny. |

**Permission:** No root privileges required.
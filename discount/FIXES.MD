# Fixes and Improvements

While working on this project, I ran into a few issues — some related to environment setup and others in the actual business logic. This document captures what was going wrong and how I fixed it.

---

## 1. Tests failing before even running

### What happened
All tests were failing with `ExceptionInInitializerError`. Nothing was actually executing.

### Why
Testcontainers wasn’t able to start MongoDB. Docker was running, but WSL2 wasn’t set up properly, so the container couldn’t start.

### Fix
- Installed WSL2
- Enabled WSL integration in Docker Desktop
- Verified everything using `docker ps`

Once this was fixed, the tests actually started running.

---

## 2. JSON not working in API

### What happened
HTTP tests were failing when trying to send/receive JSON.

### Why
Ktor wasn’t configured for JSON serialization.

### Fix
Added the missing plugin:

```kotlin
install(ContentNegotiation) {
    json()
}
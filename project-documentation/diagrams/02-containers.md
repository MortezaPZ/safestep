# Containers

شواهد: `server.js`، `app.js`، `mobile/lib/main.dart`.

```mermaid
flowchart TB
  mobile["Flutter"]
  web["کنسول وب"]
  api["Node Express و Socket.IO"]
  db["PostgreSQL یا PGlite"]
  mobile --> api
  web --> api
  api --> db
```

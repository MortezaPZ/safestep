# Context

محدوده: `main` @ `08afb0ac9a2291838fbeae3365a4dae788894b17`.

```mermaid
flowchart LR
  primary["کاربر اصلی"]
  guardian["مراقب"]
  admin["مدیر"]
  api["SafeStep"]
  primary --> api
  guardian --> api
  admin --> api
```

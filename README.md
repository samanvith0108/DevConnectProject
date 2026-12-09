# DevConnectProject

## Running locally

Requires Java 17 and PostgreSQL. The application connects to the `devconnectc`
database on `localhost:5432` as `devconnect_c`.

Set the database password in the environment before starting the application:

```powershell
$env:DB_PASSWORD = "<your database password>"
.\mvnw.cmd spring-boot:run
```
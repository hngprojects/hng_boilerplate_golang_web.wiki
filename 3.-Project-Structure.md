# Project Structure

Understanding the project structure is crucial for efficient development. Here’s an overview:

## Directories
- **`/internal`**: Contains internal configurations and models.
    - **`/config`**: Configuration setup.
    - **`/models`**: Database models and migrations.
- **`/pkg`**: Core packages and utilities.
    - **`/repository`**: Database repository interfaces and implementations.
    - **`/router`**: HTTP router setup.
- **`/services`**: Business logic and services.
- **`/tests`**: Test files for the application.
- **`/utility`**: Utility functions and helpers.

## Key Files
- **`main.go`**: Entry point of the application. Sets up configuration, database connections, and starts the HTTP server.
- **`go.mod` and `go.sum`**: Go modules files for dependency management.
- **`app-sample.env`**: Sample environment variables file.

## Example `main.go` Explanation
```go
package main

import (
    "fmt"
    "log"
    "github.com/go-playground/validator/v10"
    "github.com/hngprojects/hng_boilerplate_golang_web/internal/config"
    "github.com/hngprojects/hng_boilerplate_golang_web/internal/models/migrations"
    "github.com/hngprojects/hng_boilerplate_golang_web/pkg/repository/storage"
    "github.com/hngprojects/hng_boilerplate_golang_web/pkg/repository/storage/postgresql"
    "github.com/hngprojects/hng_boilerplate_golang_web/pkg/router"
    "github.com/hngprojects/hng_boilerplate_golang_web/utility"
)

func main() {
    logger := utility.NewLogger() 
    configuration := config.Setup(logger, "./app")
    postgresql.ConnectToDatabase(logger, configuration.Database)
    validatorRef := validator.New()
    db := storage.Connection()

    if configuration.Database.Migrate {
        migrations.RunAllMigrations(db)
    }

    r := router.Setup(logger, validatorRef, db, &configuration.App)
    utility.LogAndPrint("Server running on port 8080")
    log.Fatal(r.Listen(":8080"))
}

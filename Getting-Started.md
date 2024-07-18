# Getting Started

## Prerequisites
- Go 1.17 or later
- Two PostgreSQL servers (one for regular use, one for testing; Docker instances can be used for tests)

## Setup
1. Ensure your PostgreSQL instances are running.
2. Create and populate an `app.env` file on the project root with its keys and corresponding values as listed in `app-sample.env`.
3. Run the project from the root directory:

    ```sh
    go run main.go
    ```

You're now ready to start developing with this boilerplate!

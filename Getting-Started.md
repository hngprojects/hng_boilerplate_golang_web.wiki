# Getting Started

## Prerequisites
Before you start, ensure you have the following:
- **Go 1.17 or later**: [Install Go](https://golang.org/doc/install)
- **PostgreSQL**: Two PostgreSQL instances (one for the main database and another for tests). You can use Docker for the test database.

## Setup
1. **Clone the repository**:
    ```sh
    git clone https://github.com/Eben-DevOps/hng_boilerplate_golang_web.git
    cd hng_boilerplate_golang_web
    ```

2. **Setup PostgreSQL**:
    Ensure your PostgreSQL instances are running. You can use Docker to set up the databases quickly:
    ```sh
    docker run --name main_db -e POSTGRES_PASSWORD=password -d postgres
    docker run --name test_db -e POSTGRES_PASSWORD=password -d postgres
    ```

3. **Configure Environment Variables**:
    Create an `app.env` file at the project root and populate it with values from `app-sample.env`:
    ```env
    DB_HOST=localhost
    DB_PORT=5432
    DB_USER=postgres
    DB_PASSWORD=password
    DB_NAME=main_db
    TEST_DB_NAME=test_db
    ```


### Running_the_Application.md

**Running Locally**
```markdown
# Running the Application

## Steps to Start the Application

1. **Ensure PostgreSQL Instances are Running**:
    Make sure both your main and test PostgreSQL instances are up and running.

2. **Populate the `app.env` File**:
    Ensure all necessary environment variables are set in `app.env`.

3. **Run the Application**:
    From the project root, run:
    ```sh
    go run main.go
    ```

The application will start and be accessible at `http://localhost:8080`.

## Example Output
Upon successful startup, you should see logs indicating that the server is running:


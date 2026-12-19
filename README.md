# Petstore API Automation Framework (REST Assured)

An API test automation framework for the [Swagger Petstore](https://petstore.swagger.io/) sample API, built with Java, REST Assured and TestNG. It covers the CRUD operations of the **User** module, with both Faker-generated data and data-driven tests from Excel.

## Tech stack

| Area | Tools |
|---|---|
| Language | Java 21 |
| API testing | REST Assured |
| Test runner | TestNG |
| Serialisation | Gson, org.json |
| Test data | JavaFaker, Apache POI (Excel) |
| Reporting | Extent Reports (Spark) |
| Logging | Log4j2 |
| Build | Maven (Surefire runs `testNG.xml`) |

## Key features

- **Layered design.** Endpoint URLs (`Routes`), request methods (`UserEndpoint`), request bodies (`UserPayload`) and tests are kept in separate packages, so a URL change touches one file.
- **POJO payloads.** User request bodies are built from a Java class rather than hard-coded JSON strings.
- **Dynamic test data.** `UserTest` creates a fresh random user for each run with JavaFaker, so runs don't collide with existing records.
- **Data-driven tests.** `DDTests` creates and fetches many users from `DataDriven_Payload.xlsx` through TestNG `@DataProvider`.
- **Extent Reports.** A timestamped HTML report for every run, produced by a TestNG listener.
- **Logging.** Each test step is logged with Log4j2.

## Project structure

```
src/test/java/api
├── endpoints    Routes (base URL and paths), UserEndpoint (POST/GET/DELETE requests)
├── payloads     UserPayload (request body POJO)
├── test         UserTest (Faker data), DDTests (Excel-driven)
└── utilities    DataProviderClass, XLUtility (Excel reader), ExtentReportManager
src/test/resources
└── log4j2.xml
DataDriven_Payload.xlsx   test data for DDTests
testNG.xml                suite file
```

## Test coverage

| Test class | Scenario | Check |
|---|---|---|
| `UserTest` | Create user (`POST /user`) | Status 200 |
| `UserTest` | Get user by username (`GET /user/{username}`) | Status 200 |
| `UserTest` | Delete user (`DELETE /user/{username}`) | Status 200 |
| `DDTests` | Create users from each Excel row | Status 200 |
| `DDTests` | Get each user listed in Excel | Status 200 |

## Getting started

### Prerequisites

- JDK 21
- Maven

No API key or local setup is needed: the tests run against the public Petstore API at `https://petstore.swagger.io/v2`.

### Run

```bash
git clone https://github.com/RaghulGopinathan/petstore-framework-restassured.git
cd petstore-framework-restassured
mvn clean test
```

Or right-click `testNG.xml` in your IDE and choose **Run**.

To run the data-driven tests as well, uncomment `api.test.DDTests` in `testNG.xml`.

## Reports and logs

After a run:

- **Extent report:** `reports/Test-Report-<timestamp>.html` (open it in a browser)
- **Logs:** `logs/app.log`

Both folders are generated on every run and are excluded from Git.

## Note

The Swagger Petstore is a shared public demo, so other users' activity can occasionally affect results (for example, a user being deleted between steps).

## Author

[RaghulGopinathan](https://github.com/RaghulGopinathan)

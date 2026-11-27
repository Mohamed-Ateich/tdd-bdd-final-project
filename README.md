# Product Catalog Microservice – TDD / BDD Final Project

A RESTful microservice that serves as the product catalog backend for an eCommerce application. Administrators use the web UI to create, read, update, delete, list and search products.

Built with **Python, Flask and SQLAlchemy (PostgreSQL)**, developed using **Test Driven Development (TDD)**, and validated with **Behavior Driven Development (BDD)** using **Behave and Selenium**.

## Product Model

| Attribute   | Description                                               |
|-------------|-----------------------------------------------------------|
| id          | Unique id of the product                                  |
| name        | Name of the product                                       |
| description | Description of the product                                |
| price       | Price of the product                                      |
| available   | True if the product is available, otherwise False         |
| category    | UNKNOWN, CLOTHS, FOOD, HOUSEWARES, AUTOMOTIVE or TOOLS    |

## REST API

| Method | Endpoint                         | Action                         |
|--------|----------------------------------|--------------------------------|
| POST   | `/products`                      | Create a product               |
| GET    | `/products/<id>`                 | Read a product                 |
| PUT    | `/products/<id>`                 | Update a product               |
| DELETE | `/products/<id>`                 | Delete a product               |
| GET    | `/products`                      | List all products              |
| GET    | `/products?name=<name>`          | List products by name          |
| GET    | `/products?category=<category>`  | List products by category      |
| GET    | `/products?available=<true/false>` | List products by availability |

## Project Tasks

1. **Fake data** – `tests/factories.py` generates fake products with factory_boy.
2. **Model tests (TDD)** – `tests/test_models.py` tests Read, Update, Delete, List All, Find by Name, Find by Category and Find by Availability.
3. **Route tests (TDD)** – `tests/test_routes.py` tests the REST endpoints for Read, Update, Delete, List All and List by Name, Category and Availability.
4. **REST API** – `service/routes.py` implements the endpoints above.
5. **BDD data loading** – `features/steps/load_steps.py` loads the background products through the REST API before each scenario.
6. **BDD scenarios** – `features/products.feature` covers Read, Update, Delete, List All and Search by Name, Category and Availability in the admin UI.
7. **Step definitions** – `features/steps/web_steps.py` implements button clicks, result checks and flash message checks with Selenium.

## Running the Tests

Install dependencies:

```bash
bash bin/setup.sh
```

Run the unit tests with coverage:

```bash
nosetests
```

Start the service and run the BDD tests:

```bash
honcho start
behave
```

## License

Licensed under the Apache License. See [LICENSE](LICENSE).

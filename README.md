# Fibonacci: E-Store Watch Shop

[![Tests](https://github.com/AparCode/fibonacci/actions/workflows/tests.yml/badge.svg)](https://github.com/AparCode/fibonacci/actions/workflows/tests.yml)
![Java](https://img.shields.io/badge/Java-11%2B-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.6-6DB33F)
![Angular](https://img.shields.io/badge/Angular-14-DD0031)

Fibonacci is an online watch store that my team of five built for our software engineering course at RIT. It's a full-stack web app: an Angular storefront talks to a Spring Boot REST API, and the API keeps products, users and shopping carts in JSON files. Shoppers can browse and search watches, sign up, keep a cart that persists between logins, reserve an item and check out, while an admin account manages the inventory.

![Fibonacci home page with the product carousel](docs/screenshots/home.png)

## In Action

| Product list | Shopping cart |
|:---:|:---:|
| ![Product list with search box and watch cards](docs/screenshots/products.png) | ![Logged-in shopper's cart with Reserve, remove and Checkout buttons](docs/screenshots/cart.png) |

These screenshots come from running the API and the UI locally in December 2026, with a throwaway test account.

## Features

- **Browse and Search** - A homepage carousel, a product list and a search box that filters watches by name.
- **Product Details** - Brand, case material, case diameter, condition, cost, description and stock for each watch.
- **Accounts** - Sign up and log in, with warnings for invalid input, wrong credentials or a username that is already taken.
- **Persistent Cart** - Add and remove watches, and your cart is still there when you log back in.
- **Reservations** - Reserve one item from your cart, which takes it out of the available stock until you un-reserve it.
- **Checkout** - Buys what's in stock and leaves anything out of stock in the cart. There's no payment step; it's a simulation.
- **Inventory Management** - The admin account can add, edit and delete products, with type checks on the numeric fields.

## How It Works

```mermaid
flowchart LR
    subgraph UI["Angular 14 UI (port 4200)"]
        Pages["Pages<br/>home, products, detail,<br/>cart, login, signup, management"] --> Services["Angular services<br/>product, login, signup, cart"]
    end
    subgraph API["Spring Boot REST API (port 8080)"]
        Controllers["Controllers<br/>Product, Login, ShoppingCart"] --> DAOs["DAO interfaces"]
        DAOs --> FileDAOs["File-backed DAOs<br/>(Jackson)"]
    end
    Services -- "HTTP + JSON" --> Controllers
    FileDAOs --> Data[("estore-api/data/<br/>products, users,<br/>shoppingCarts .json")]
```

The API follows a controller, model and persistence layering. Each controller depends on a DAO interface, and the file-backed DAO implementations load the JSON files at startup and write them back after every change.

| Method | Endpoint | What it does |
|---|---|---|
| `GET` | `/products` | List every product |
| `GET` | `/products/?name={text}` | Search products by name |
| `GET` | `/products/{id}` | Get one product |
| `POST` | `/products` | Create a product |
| `PUT` | `/products` | Update a product |
| `DELETE` | `/products/{id}` | Delete a product |
| `POST` | `/login/auth` | Log in |
| `POST` | `/login` | Register a new user |
| `PUT` | `/login` | Update a user |
| `GET` `POST` `DELETE` | `/shopping-carts/{username}/cart` | Read a cart, add an item, remove an item |
| `POST` `DELETE` | `/shopping-carts/{username}/cart/reserve` | Reserve or un-reserve an item |
| `POST` | `/shopping-carts/{username}/cart/checkout` | Check out |

The [design document](docs/DesignDoc.md) ([PDF](docs/DesignDoc.pdf)) has our user stories, domain model, UML diagrams and the rest of the design write-up.

## Team & Contributions

This was a team project for SWEN 261 (Team 04). The code in this repository is a snapshot of our final team repository, so its Git history doesn't show who wrote what.

- Aparnaa Senthilnathan (me!)
- Bishop Oparaugo
- Luke Wyland
- Nate Mount
- Richard Wituszynski

**My part** - I implemented the update-product function and the user registration class, and I formatted the site's elements, including the navigation bar, with HTML and Angular Bootstrap.

From our final presentation, the rest of the team's work was:

- **Luke** - Shopping cart and reservations, plus JUnit tests.
- **Bishop** - Organization, early documentation and the acceptance test plan, test fixes, and product details and retrieval.
- **Nate** - User classes, login, test cases and UI work.
- **Richard** - Angular login and registration services and forms, routing guards, the carousel and tooltips.

We worked in four sprints with Trello, Slack, feature branches, standups and retrospectives.

## Limitations

This is a course project that runs on your own machine, not a production store. Some things to know:

> [!WARNING]
> Don't reuse any real password here. Passwords are stored and compared as plain text in `estore-api/data/users.json`, and the API logs user objects, including passwords. Login state lives in the browser's `localStorage`, so the admin and cart route guards only run in the UI, and the cart endpoints trust whatever username is in the URL. There's no server-side authentication or authorization.

- **No Database** - Data lives in JSON files, and reservations and checkout update separate files without transactions.
- **No Payments** - Checkout only updates stock and the cart.
- **Local Only** - The UI calls `http://localhost:8080` directly, and the app was never deployed.
- **Team-Reported Numbers** - Our design document reports 90.0% code coverage and 33 user stories passing their acceptance criteria. Those are the team's results from the course, and I haven't re-measured them.
- **Test Warnings** - The Angular tests pass, but some component specs log "not a known element" errors because their test modules don't import ng-bootstrap. One spec file (`signup.service.specs.ts`) doesn't match the `.spec.ts` naming, so it isn't run.

## Running It Locally

You'll need Java 11 or newer, Maven, and Node.js with npm. I last ran it with JDK 21, Maven 3.9 and Node 22.

First, clone the repository and start the REST API from the repository root. It has to be the root, because the API opens its data files at `estore-api/data/`:

```bash
mvn -f estore-api/pom.xml compile exec:java
```

Then, in a second terminal, install the UI's dependencies and start it:

```bash
cd estore-ui/angular-estore-ui
npm install
npx ng serve --open
```

Finally, the store opens at http://localhost:4200. You can create an account from the Login page.

> [!NOTE]
> The API saves every change back into the JSON files under `estore-api/data/`. If you want to keep the original sample data, run `git restore estore-api/data` when you're done.

## Testing

The backend has JUnit 5 and Mockito tests for the controller, model and persistence tiers. To run them, use this command:

```bash
mvn -f estore-api/pom.xml test
```

To get a JaCoCo coverage report as well, run `mvn -f estore-api/pom.xml clean test jacoco:report` and open `estore-api/target/site/jacoco/index.html`. The pom also has per-tier runs, such as `mvn -f estore-api/pom.xml exec:exec@tests-and-coverage`.

The frontend has Karma and Jasmine tests. To run them once in headless Chrome, use this command:

```bash
cd estore-ui/angular-estore-ui
npm run test:ci
```

In December 2026, all 81 backend tests and all 21 frontend tests passed, and GitHub Actions runs both suites plus a production build of the UI on every push.

## Project Structure

```
fibonacci/
├── estore-api/                  # Spring Boot REST API
│   ├── data/                    # JSON files for products, users and carts
│   └── src/
│       ├── main/java/.../estoreapi/
│       │   ├── controller/      # REST controllers
│       │   ├── model/           # Product, User, ShoppingCart
│       │   └── persistence/     # DAO interfaces and file-backed DAOs
│       └── test/                # JUnit tests for each tier
├── estore-ui/angular-estore-ui/ # Angular storefront
│   └── src/app/                 # Pages, services and route guards
├── docs/                        # Design document, UML and screenshots
└── etc/                         # Acceptance test plan
```

## License

MIT License, copyright our whole team. See [LICENSE](LICENSE) for details.

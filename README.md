# ShopCo – CI/CD Case Study

A Jenkins pipeline with build, test and deploy stages for an e-commerce backend. The application, the test environment and Jenkins all run in Docker.

## Overview

ShopCo is a REST backend for a small online shop (products, cart, orders, login). The case study focuses less on the application itself and more on quality assurance and delivery:

- **Jenkins pipeline** with five stages: build, unit and integration tests, end-to-end tests, staging deploy and manual approval for production
- **Docker**: multi-stage image for the application, Docker Compose for the database and test environment, a dedicated Jenkins container with the Docker CLI
- **Test pyramid**: unit and integration tests with Jest, end-to-end tests with Cypress, minimum coverage of 80%

## Architecture

```mermaid
graph LR
  Browser -->|HTTP| App["shopco-app<br/>Node.js 20 + Express"]
  App -->|Prisma| DB[("PostgreSQL 16")]
  App -->|REST, mocked| Ext["Payment and email service"]
  Jenkins["Jenkins container<br/>+ Docker CLI"] -->|docker.sock| Docker["Docker host"]
  Docker --> App
  Docker --> DB
```

The detailed diagram is in [`architektur.mmd`](architektur.mmd).

## Pipeline

The pipeline is defined in the [`Jenkinsfile`](Jenkinsfile) and polls the repository for changes every 5 minutes.

| Stage | What happens |
| --- | --- |
| 1. Build | `npm ci` and `prisma generate` |
| 2. Unit and integration tests | Starts a test database with Docker Compose, applies the migrations and runs Jest with coverage. The JUnit and coverage reports are published in Jenkins. |
| 3. End-to-end tests | Builds the app image, starts the app, database and Cypress as containers and runs the browser tests. Screenshots and videos are archived. |
| 4. Deploy to staging | Only on `main`: builds the image via [`scripts/deploy.sh`](scripts/deploy.sh) |
| 5. Manual approval | Only on `main`: waits for confirmation before releasing to production |

**Note:** The deploy stages are simulated. There is no real staging or production server. `deploy.sh` builds the image; pushing to a registry and `kubectl apply` are prepared as placeholders.

All test containers and volumes are removed after each run.

## Tests

![Test pyramid](testpyramide.svg)

| Level | Tool | Scope |
| --- | --- | --- |
| Unit tests | Jest | Services for auth, cart, orders, discounts, taxes, shipping, inventory, payment, email and product search |
| Integration tests | Jest + Supertest against a real PostgreSQL database | API endpoints for auth, products and orders |
| End-to-end tests | Cypress | Login, product search and the full checkout in the browser |

External services (payment, email) are replaced with a fetch mock in unit tests and with `cy.intercept` in Cypress. The coverage threshold is 80% of statements; below that, the build fails.

## Run locally

Requirements: Docker and Node.js 20.

```bash
# Start the database
docker compose up -d db

# Install dependencies and prepare the database
cp .env.example .env   # set DATABASE_URL to localhost:5433
npm ci
npm run prisma:migrate
npm run prisma:seed

# Start the application (http://localhost:3000)
npm run dev
```

### Run the tests

```bash
# Start the test database
docker compose -f docker-compose.test.yml up -d db-test

npm run test:unit
npm run test:integration
npm run test:coverage

# End-to-end tests, fully in containers
docker compose -f docker-compose.test.yml --profile e2e up -d --wait --build
docker compose -f docker-compose.test.yml --profile e2e run --rm cypress cypress run
```

### Start Jenkins

```bash
docker build -f Dockerfile.jenkins -t my-jenkins .
docker run -d --name jenkins -p 8080:8080 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  my-jenkins
```

Then open Jenkins at http://localhost:8080 and create a pipeline job that uses the `Jenkinsfile` from this repository.

## API

| Method | Path | Auth |
| --- | --- | --- |
| `GET` | `/api/health` | – |
| `POST` | `/api/auth/register`, `/login`, `/forgot-password`, `/reset-password` | – |
| `GET` | `/api/auth/me` | JWT |
| `GET` | `/api/products`, `/api/products/categories`, `/api/products/:id` | – |
| `GET`, `POST`, `DELETE` | `/api/orders/cart`, `/api/orders/cart/items` | JWT |
| `POST` | `/api/orders/checkout` | JWT |
| `GET` | `/api/orders`, `/api/orders/:id` | JWT |

## Tech stack

Node.js 20, Express, PostgreSQL 16, Prisma, JWT, Jest, Supertest, Cypress, Docker, Docker Compose, Jenkins

# Symfony

**English** | [Русский](README.ru.md)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [About the Project](#about-the-project)
  - [Load Test Results](#load-test-results)
  - [Overview](#overview)
  - [Project Features](#project-features)
  - [Current Status](#current-status)
  - [Frontend Application](#frontend-application)
  - [Frontend Screenshots](#frontend-screenshots)
    - [Storefront](#storefront)
  - [About the Author](#about-the-author)
- [Architecture and Technology Stack](#architecture-and-technology-stack)
  - [Service Architecture](#service-architecture)
    - [API Gateway](#api-gateway)
  - [Application Areas](#application-areas)
  - [Source Directory](#source-directory)
  - [Project Structure](#project-structure)
  - [Tech Stack and Component Roles](#tech-stack-and-component-roles)
- [Setup and Deployment](#setup-and-deployment)
  - [External Prerequisites](#external-prerequisites)
  - [Run With Docker Compose](#run-with-docker-compose)
    - [Runtime Profiles](#runtime-profiles)
  - [PHP Image Multi-stage Build](#php-image-multi-stage-build)
  - [Included Tools](#included-tools)
  - [Git Identity](#git-identity)
  - [Doctrine Database Setup](#doctrine-database-setup)
  - [Run With Kubernetes](#run-with-kubernetes)
- [Application Workflows](#application-workflows)
  - [Admin Moderation and Notifications](#admin-moderation-and-notifications)
  - [News Export and Batch Processing](#news-export-and-batch-processing)
  - [Online Store Domain](#online-store-domain)
  - [gRPC Contracts and Service Flows](#grpc-contracts-and-service-flows)
  - [Elasticsearch Catalog Indexing](#elasticsearch-catalog-indexing)
- [API and Authentication](#api-and-authentication)
  - [API Documentation](#api-documentation)
  - [JWT Authentication](#jwt-authentication)
  - [API Endpoints](#api-endpoints)
    - [API Gateway Public API](#api-gateway-public-api)
    - [Symfony API](#symfony-api)
    - [Catalog Service API](#catalog-service-api)
    - [Cart Service API](#cart-service-api)
- [Monitoring and Performance](#monitoring-and-performance)
  - [Monitoring and Load Testing](#monitoring-and-load-testing)
    - [Current Performance Baseline](#current-performance-baseline)
    - [Elasticsearch Delivery and Measured Progress](#elasticsearch-delivery-and-measured-progress)
    - [Task 9 Performance Result](#task-9-performance-result)
  - [Kubernetes Monitoring](#kubernetes-monitoring)
    - [Performance and resource references](#performance-and-resource-references)
- [Development History](#development-history)
  - [Tasks](#tasks)
    - [`Task 1`: Swagger setup and baseline News API preparation - done](#task-1-swagger-setup-and-baseline-news-api-preparation---done)
    - [`Task 2`: JWT authentication and authorization endpoints - done](#task-2-jwt-authentication-and-authorization-endpoints---done)
    - [`Task 3`: Add access control for the News API - done](#task-3-add-access-control-for-the-news-api---done)
    - [`Task 4`: Add email and internal notifications - done](#task-4-add-email-and-internal-notifications---done)
    - [`Task 5`: Export news to S3 through a queue - done](#task-5-export-news-to-s3-through-a-queue---done)
    - [`Task 6`: Refine frontend application for the existing API - done](#task-6-refine-frontend-application-for-the-existing-api---done)
    - [`Task 7`: Backend service architecture with nginx API Gateway, main Symfony service, and internal gRPC - completed](#task-7-backend-service-architecture-with-nginx-api-gateway-main-symfony-service-and-internal-grpc---completed)
      - [`Task 7.1`: Develop Catalog Service and Order/Cart Service backend services - completed](#task-71-develop-catalog-service-and-ordercart-service-backend-services---completed)
      - [`Task 7.2`: Complete Cart/Order endpoints that require gRPC integrations - completed](#task-72-complete-cartorder-endpoints-that-require-grpc-integrations---completed)
      - [`Task 7.3`: Implement the external API Gateway for the public REST/HTTP contract - completed](#task-73-implement-the-external-api-gateway-for-the-public-resthttp-contract---completed)
    - [`Task 8`: Monitoring and load testing for the online store - completed](#task-8-monitoring-and-load-testing-for-the-online-store---completed)
    - [`Task 9`: Application performance optimization, RPS improvement, and PHP environment tuning - completed](#task-9-application-performance-optimization-rps-improvement-and-php-environment-tuning---completed)
    - [`Task 10`: Elasticsearch catalog read model for search, filtering, aggregations, and presets - done](#task-10-elasticsearch-catalog-read-model-for-search-filtering-aggregations-and-presets---done)
    - [`Task 11`: Kubernetes load testing and monitoring - documented](#task-11-kubernetes-load-testing-and-monitoring---documented)
    - [`Task 12`: Online store frontend development - done](#task-12-online-store-frontend-development---done)
  - [Changelog](#changelog)
    - [2026-04-16](#2026-04-16)
    - [2026-04-10](#2026-04-10)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## About the Project

The platform combines a news publishing system with an online store. Editors moderate news in EasyAdmin. Shoppers use the storefront to find products, manage a cart, place orders, and view past purchases. The API Gateway routes public requests to the main Symfony application and the catalog and cart services.

The main Symfony application lives in `symfony`.

### Load Test Results

| Environment and source | Recorded result | Evidence |
| --- | --- | --- |
| Docker Compose · Grafana | **≈1,750 HTTP requests/s** on average during the stable part of the load test. | [Grafana dashboard screenshot](<docs/images/test dashboard-1790239018436.png>) |
| Docker Compose `load_test` · k6 | **525.54 HTTP requests/s** on average, **p95 307.64 ms**, **0.00% HTTP failures**. Mixed catalog browsing, cart, and checkout traffic with 300 virtual users. In this final Task 9 run, the catalog used PostgreSQL without Elasticsearch, before the additional persistent connection tuning in Task 10. | [Task 9 test results](#task-9-performance-result) |
| Kubernetes · Grafana | **≈1,400 RPS** at the observed peak. The dashboard shows latency, PHP-FPM queues, and ready Pods during HPA scaling. | [Grafana dashboard screenshot](<symfony/docs/images/11 task Symfony services _ Kubernetes _ Combined-1793541598970.png>) |
| Kubernetes · Elasticsearch Logs and Kibana | **≈1,300–1,500 completed Gateway requests/s** in the later test with higher concurrency, measured from HTTP access logs. | [Test report](symfony/docs/task-11.md#additional-run-with-higher-concurrency) · [Kibana screenshot from an earlier run](<symfony/docs/images/11 task kuber RPS.png>) |

**Hardware reference (1.00×)** — Intel Core i9-13900KF, Ubuntu 22.04 under WSL2. The report covers CPU and memory tests with Sysbench, storage tests with FIO, and a separate two-thread run for comparison with 2-vCPU environments. [Benchmark and comparison methodology](docs/performance/hardware-benchmark.md#normalized-machine-comparison)

[Monitoring and k6 scenarios](#monitoring-and-load-testing) · [Kubernetes monitoring and HTTP logs](#kubernetes-monitoring)

### Overview

At checkout, the cart and order service calls the catalog service over gRPC to deduct stock. The catalog saves a snapshot of each purchased product. Each order item records the price paid and a reference to its snapshot, so the order still shows the original name, image, and price after the catalog changes.

The API exposes news, authentication, current-user, and notification operations under `api/v1`. The EasyAdmin back office manages users, groups, news, statuses, and other administrative data. News moderation is performed in the admin UI, and moving a news item to `on_moderation` creates notifications for administrators.

### Project Features

**Authentication**

- JWT authentication with access tokens, refresh tokens, HttpOnly cookies, CSRF protection for unsafe API methods, login throttling, and Cloudflare Turnstile validation.
**News and moderation**

- News API with list/detail endpoints, pagination, sorting, serialization groups, and visibility rules based on the current user.
- Notification API for reading, marking as read, and deleting the current user's notifications.
- EasyAdmin back office for managing users, groups, news, statuses, and related data.
- Moderation workflow where news entering the `on_moderation` status notifies administrators by email and by internal notifications.
**Online store**

- Search the catalog and filter by category, price, or availability.
- Add products to a guest cart and transfer them to an account cart after signing in.
- Place an order and view its items and purchase prices in the order history.

**Development environment**

- Docker Compose environment with PostgreSQL, Symfony CLI tooling, Swagger UI, migrations, fixtures, and local development commands.

### Current Status

- Docker-based local environment is configured
- Swagger UI is available for `api/v1`
- OpenAPI specification is generated automatically at runtime
- JWT authentication, refresh tokens, logout, and CSRF support are prepared
- News list/detail API endpoints are available
- Notification API endpoints are available for authenticated users
- EasyAdmin-driven news moderation can notify administrators
- Checkout creates an order with the status `pending`. Payment and delivery are planned.

### Frontend Application
The React and Refine frontend includes news and notification screens alongside the storefront. Shoppers can browse the catalog as guests and sign in to complete a purchase.

[Frontend repository](https://github.com/ivanserg0692/symfony2026-frontend)

### Frontend Screenshots
![Frontend news list](symfony/docs/images/frontend/news_list.png)

![Frontend notification list](symfony/docs/images/frontend/notification_list.png)

#### Storefront

*Browse the catalog and filter products*

![Browse the catalog and filter products](symfony/docs/images/frontend/storefront/catalog.jpg)

*Check the price and availability on the product page*

![Check the price and availability on the product page](symfony/docs/images/frontend/storefront/product.jpg)

*Review items in the guest cart*

![Review items in the guest cart](symfony/docs/images/frontend/storefront/guest-cart.jpg)

*Review quantities and the total before placing an order*

![Review quantities and the total before placing an order](symfony/docs/images/frontend/storefront/checkout.jpg)

[Full storefront walkthrough](symfony/docs/storefront.md#english) · [English guide in the frontend repository](https://github.com/ivanserg0692/symfony2026-frontend/blob/8a747dc9471d3d97c7de63dc80a8fba44e90ed09/docs/storefront.md)

### About the Author

I built the storefront checkout around a boundary between two services. The catalog owns stock and product snapshots, while the cart and order service owns order items and purchase prices. I used the same boundary for order history: after verifying access to an order, the service fetches its product snapshots in one gRPC request.

## Architecture and Technology Stack

### Service Architecture

The public REST/HTTP entrypoint is the API Gateway. Backend service endpoints are internal service contracts; client-facing external API routes are defined at the gateway level.

<!-- plantuml src="symfony/docs/plantuml/service-architecture/components.puml" alt="Service architecture overview" out="symfony/docs/images/plantuml/service-architecture/components.png" -->
![Service architecture overview](symfony/docs/images/plantuml/service-architecture/components.png)
<!-- /plantuml -->

<!-- plantuml src="symfony/docs/plantuml/service-architecture/request-workflow.puml" alt="External API request workflow" out="symfony/docs/images/plantuml/service-architecture/request-workflow.png" -->
![External API request workflow](symfony/docs/images/plantuml/service-architecture/request-workflow.png)
<!-- /plantuml -->

#### API Gateway

The `api-gateway` service is the public REST/HTTP entrypoint for client applications. It is implemented with nginx and routes external `/api/v1/...` requests to the internal Symfony, Catalog, and Cart service routes.

Gateway routing is described in `api-gateway/routes.json`. The base public OpenAPI metadata is stored separately in `api-gateway/openapi-header.json`, so common OpenAPI fields can be changed without editing the route manifest or generated files.

Run `npm run gateway:generate` to regenerate both Gateway artifacts from the same source configuration:

- nginx route config: `api-gateway/nginx/snippets/generated-api-gateway-routes.conf`;
- public Gateway OpenAPI contract: `symfony/public/api-gateway/openapi.json`.

The generator implementation lives in `scripts/generate-api-gateway.mjs`. Shared nginx proxy/auth settings live in `api-gateway/nginx/snippets/`.

Service OpenAPI specs remain internal source contracts. The generated Gateway OpenAPI spec is the public client contract.

### Application Areas

| Area | Purpose |
| --- | --- |
| Public API | JSON endpoints for authentication, news, notifications, cart, and order reads. |
| Catalog service | Product catalog boundary that owns products, catalog elements, prices, attributes, images, stock rows, and product snapshots. |
| Cart and Orders | Customer cart and order boundary that owns active carts, order creation, order items, item prices, and authenticated order responses. |
| gRPC integration | Internal service contracts for checkout stock deduction and trusted batch product snapshot reads. |
| Checkout flow | Order creation workflow that performs final stock deduction, stores item prices in `OrderItem`, and links order items to immutable Catalog snapshots. |
| Swagger/OpenAPI | Runtime API contract for routes that match `^/api/v1`. |
| EasyAdmin | Back-office UI for administrators. It is not represented as API endpoints in Swagger. |
| Internal workflows | Doctrine listeners, Messenger messages, Mailer, Notifier logic, and order consistency checks that react to application state changes. |
| Console tooling | Bootstrap and maintenance commands such as JWT key initialization, admin sync, migrations, fixtures, and refresh-token cleanup. |

### Source Directory

Project files are mounted from `symfony` into `/workspace` inside the container.

### Project Structure

- `symfony` contains the Symfony application codebase
- `docker` stores Docker-related files
- `docker-compose.yml` defines the local development container setup

### Tech Stack and Component Roles

| Component | Purpose |
| --- | --- |
| PHP `8.4+` | Runtime for the Symfony application. |
| Symfony Framework Bundle `8.0.8` | Core application framework, service container integration, routing, and configuration. |
| Symfony Runtime `8.0.8` | Boots the application through Symfony Runtime and keeps entry points consistent. |
| Symfony Console `8.0.8` | Provides CLI commands for maintenance, migrations, fixtures, and project tooling. |
| Symfony Asset `8.0.8` | Generates paths for static assets used by the admin UI and documentation pages. |
| Symfony Dotenv `8.0.8` | Loads local environment variables from `.env` files. |
| Symfony YAML `8.0.8` | Reads YAML configuration files. |
| Symfony Security Bundle `8.0.8` | Provides firewalls, access control, authenticators, voters, and user authorization. |
| Symfony Validator `8.0.8` | Validates request DTOs and entity/form input. |
| Symfony Serializer `8.0.8` | Serializes API responses and controls output through serialization groups. |
| Symfony Rate Limiter `8.0.8` | Limits repeated login attempts. |
| Symfony Property Access `8.0.8` | Reads and writes object properties for forms, serializers, and framework integrations. |
| Symfony Property Info `8.0.8` | Extracts property type metadata for serializers, validators, and API documentation. |
| Symfony Monolog Bundle `4.0.2` | Integrates Monolog logging with Symfony. |
| Symfony Messenger `8.0.8` | Handles application messages and asynchronous processing. |
| Symfony AMQP Messenger `8.0.6` | Adds AMQP transport support for Messenger queues. |
| Symfony Mailer `8.0.8` | Sends application email messages. |
| Symfony Notifier `8.0.8` | Sends notifications through configured channels. |
| Doctrine ORM `3.6.3` | Maps entities and persists application data. |
| Doctrine Bundle `3.2.2` | Integrates Doctrine ORM and DBAL into Symfony. |
| Doctrine Migrations Bundle `4.0.0` | Manages database schema migrations. |
| Doctrine Fixtures Bundle `4.3.1` | Loads development and test seed data. |
| PostgreSQL | Main relational database. |
| EasyAdmin Bundle `5.0.6` | Provides the admin panel for users, groups, news, statuses, and related entities. |
| LexikJWTAuthenticationBundle `3.2.0` | Issues and validates access JWTs for the API. |
| GesdinetJWTRefreshTokenBundle `2.0.0` | Stores, rotates, refreshes, revokes, and cleans up refresh tokens. |
| PixelOpen Cloudflare Turnstile Bundle `0.5.0` | Validates Cloudflare Turnstile tokens before login continues. |
| NelmioCorsBundle `2.6.1` | Adds CORS headers for browser clients using cross-origin API requests. |
| Nelmio ApiDoc Bundle `5.9.5` | Generates API documentation from routes, attributes, and schemas. |
| Swagger-PHP `5.8.3` | Provides OpenAPI attributes used by the API documentation. |
| Pagerfanta `4.8.0` | Handles paginated API responses. |
| Pagerfanta Doctrine ORM Adapter `4.7+` | Connects Doctrine queries to Pagerfanta pagination. |
| Gedmo Doctrine Extensions `3.22.0` | Provides reusable Doctrine behaviors. |
| StofDoctrineExtensionsBundle `1.15.3` | Integrates Gedmo Doctrine Extensions with Symfony. |
| phpDocumentor Reflection DocBlock `6.0.3` | Reads PHPDoc metadata used by framework and documentation tooling. |
| PHPStan PHPDoc Parser `2.3.2` | Parses PHPDoc types for metadata and documentation support. |
| Twig CSS Inliner Extra `3.24.0` | Inlines CSS in Twig-rendered HTML, mainly for email templates. |
| Twig Inky Extra `3.24.0` | Adds Inky email markup support to Twig templates. |
| FakerPHP Faker `1.24.1` | Generates fake data for fixtures and local development. |
| Symfony Maker Bundle `1.67.0` | Generates Symfony boilerplate during development. |
| Symfony Debug Bundle `8.0.8` | Adds debugging helpers in development. |
| Symfony Web Profiler Bundle `8.0.8` | Provides the Symfony profiler toolbar and request diagnostics in development. |
| Symfony Stopwatch `8.0.8` | Measures code execution time for profiling and diagnostics. |
| Symfony Flex `2.10.0` | Manages Symfony recipes during dependency installation and updates. |
| Docker Compose | Runs the local development services. |

## Setup and Deployment

### External Prerequisites

Install the following tools on the machine where you run the corresponding project commands:

| Tool | Purpose |
|---|---|
| Docker | Builds images and runs containers. |
| Docker Compose | Runs the existing Compose environments. |
| `kubectl` | Prepares cluster access and manages Kubernetes Secrets and maintenance Jobs. |
| Helm | Installs, upgrades, and rolls back the Kubernetes release. |
| OpenSSL | Validates the Auth JWT key pair during bootstrap. |
| `kind` | Required only for the local Kubernetes runtime. |
| `k3s` | Checked only when the k3s runtime is selected. |

Run `npm run prerequisites:check` after selecting the environment: `set:dev` and `set:load-test` check kind, while the default `prod` configuration checks an existing Kubernetes cluster. Set `K8S_RUNTIME=k3s` in the selected environment configuration when deploying to k3s. The command does not install anything.

### Run With Docker Compose

The production stack is the default Compose environment. Development and load testing are enabled explicitly through their environment override files. Activate one context in the current terminal, then use ordinary `docker compose` and environment-neutral npm commands.

| Environment | Compose project | PHP runtime | Configuration |
|---|---|---|---|
| Production (default) | `symfony2026` | Regular production traffic; PHP-FPM with Nginx and OPcache; `APP_ENV=prod`, `APP_DEBUG=0` | `.env.compose`, `.env`, `.env.local`, `docker-compose.yml` |
| Performance test | `symfony2026-load-test` | Isolated measurements with production-like PHP behavior and no development diagnostics; `APP_ENV=prod`, `APP_DEBUG=0` | `.env.compose`, `.env`, `.env.local`, `.env.load_test`, `docker-compose.yml`, `docker-compose.load-test.yml` |
| Development | `symfony2026-dev` | Symfony CLI, detailed application logs, Symfony profiler, and Xdebug; `APP_ENV=dev`, `APP_DEBUG=1` | `.env.compose`, `.env`, `.env.local`, `.env.dev`, `docker-compose.yml`, `docker-compose.dev.yml` |

`COMPOSE_PROJECT_NAME` gives each environment its own Compose project, generated networks, and named volumes. The stacks still use the same explicit container names and host ports, so stop the current environment before starting another one. Only Compose control and environment selector variables remain active until the current shell is closed or another context is sourced.

The repository provides npm helpers that automatically load the required environment files and open a configured interactive shell:

```bash
npm run set:prod
npm run set:dev
npm run set:load-test
```

Each helper loads `.env.compose` and, for development or performance testing, the corresponding selector override. `COMPOSE_ENV_FILES` then tells Docker Compose to read `.env` and `.env.local` for interpolation, with `.env.local` taking precedence. Secrets from `.env.local` are not exported into the interactive shell; they enter only Compose and the services that explicitly receive them. Commands such as `docker compose`, `npm run db:migrate`, and `npm run db:fixtures` executed inside that shell use the selected Compose project and configuration. The helpers select the environment only; they do not build or start containers. Run `exit` to leave the configured shell and return to the previous terminal context.

Prepare `.env` and start production from the repository root:

```bash
cp .env.example .env
set -a
. ./.env.compose
set +a
unset COMPOSE_PROJECT_NAME COMPOSE_FILE
docker compose up --build -d
```

Stop production, build the development PHP image, and start development:

```bash
docker compose down
set -a
. ./.env.compose
. ./.env.dev
set +a
docker compose build symfony-cli
docker compose up -d
```

Stop development:

```bash
docker compose down
```

Activate the load-test context before starting it or running shared database scripts:

```bash
set -a
. ./.env.compose
. ./.env.load_test
set +a
docker compose up -d
npm run db:migrate
npm run db:fixtures
```

The activation commands must be repeated in every new terminal. `set +a` only disables automatic export for later assignments; it does not remove the loaded Compose control and selector variables. Do not source `.env.local` into the interactive shell.

Open a shell inside the production CLI container:

```bash
docker compose exec symfony-cli bash
```

Symfony CLI and Composer are installed in the development image. Run them in development with:

```bash
docker compose run --rm symfony-cli symfony --help
docker compose run --rm symfony-cli composer install
```

PHP console commands work in both images. The following commands target production by default:

```bash
docker compose run --rm symfony-cli php bin/console about
docker compose run --rm symfony-cli php bin/console cache:clear
```

Clear Symfony cache for all applications with a 1 GB PHP memory limit, then restart all PHP nodes to reset their runtime caches:

```bash
npm run docker:cache:clear:php
```

Restart only the PHP nodes after updating application code:

```bash
npm run docker:restart:php
```

Recreate the entire active stack after changing environment variables or Compose configuration:

```bash
npm run docker:recreate
```

These commands use the Compose environment already activated in the current shell and do not load `.env` files themselves.

Initialize JWT keys after dependencies are installed:

```bash
docker compose exec -T symfony-cli bash bin/init-jwt
```

Sync the bootstrap admin user from environment variables:

```bash
docker compose exec -T symfony-cli php bin/console app:user:sync-admin
```

#### Runtime Profiles

The project provides three standard runtime profiles. Production is the default Compose environment and uses the `prod` image target with PHP-FPM, Nginx, OPcache, `APP_ENV=prod`, and `APP_DEBUG=0`. Load testing is a dedicated performance-test profile: it uses `.env.load_test` and `docker-compose.load-test.yml`, keeps production-like PHP behavior without development diagnostics, and runs as the isolated `symfony2026-load-test` Compose project. Development is enabled through `.env.dev` and `docker-compose.dev.yml`; it uses the `dev` image target with Symfony CLI, Composer, Xdebug, the Symfony profiler, detailed application logs, `APP_ENV=dev`, and `APP_DEBUG=1`.

```bash
# Production
set -a
. ./.env
set +a
docker compose up -d
docker compose down

# Development
set -a
. ./.env
. ./.env.dev
set +a
docker compose up -d
docker compose down
```

### PHP Image Multi-stage Build

The shared PHP Dockerfile separates extension compilation from the final runtime images. Common extensions are built once, production adds OPcache, development adds Xdebug, and only the required compiled artifacts and runtime libraries are copied into the final targets.

<!-- plantuml src="symfony/docs/plantuml/php-multi-stage-build/stages.puml" alt="PHP multi-stage image build" out="symfony/docs/images/plantuml/php-multi-stage-build/stages.png" -->
![PHP multi-stage image build](symfony/docs/images/plantuml/php-multi-stage-build/stages.png)
<!-- /plantuml -->

| Target | Runtime contents | Excluded by design |
| --- | --- | --- |
| `prod` | PHP-FPM, Nginx, RoadRunner, Composer, common extensions, OPcache, and required shared libraries | Xdebug, Symfony CLI, compilers, headers, and `*-dev` packages |
| `dev` | Common runtime and extensions, Xdebug, Composer, Symfony CLI, Git, and development utilities | Production-only OPcache configuration and Nginx runtime |

Project references:

- [Detailed PHP multi-stage build documentation](symfony/docs/php-multi-stage-build.md)
- [PHP Dockerfile](docker/php-symfony-cli/Dockerfile)
- [Production Compose configuration](docker-compose.yml)
- [Development Compose override](docker-compose.dev.yml)
- [Production OPcache configuration](docker/php-symfony-cli/opcache-prod.ini)
- [Production PHP-FPM configuration](docker/php-symfony-cli/php-fpm-prod.conf)
- [Production Nginx configuration](docker/php-symfony-cli/nginx-prod.conf)
- [Development Xdebug configuration](docker/php-symfony-cli/xdebug.ini)
- [PlantUML source](symfony/docs/plantuml/php-multi-stage-build/stages.puml)
- [Pull Request 13](https://github.com/ivanserg0692/symfony2026/pull/13)

### Included Tools

The runner image includes `symfony`, `php`, and `composer`.

### Git Identity

Set your git identity in `.env` for git operations inside the container:

```env
GIT_AUTHOR_NAME="Your Name"
GIT_AUTHOR_EMAIL="you@example.com"
GIT_COMMITTER_NAME="Your Name"
GIT_COMMITTER_EMAIL="you@example.com"
```

### Doctrine Database Setup

The repository includes shared database maintenance scripts for all Doctrine-backed Symfony services listed in `DATABASE_SERVICE_TARGETS` in the root `.env`.

Run database maintenance through npm scripts from the repository root:

```bash
npm run db:create
npm run db:status
npm run db:migrate
npm run db:init
npm run db:fixtures
```

For development, activate its Compose context first and use the same database scripts:

```bash
set -a
. ./.env
. ./.env.dev
set +a
npm run db:init
npm run db:migrate
```

`db:init` creates missing databases and then applies migrations. `db:fixtures` loads fixtures separately and is intentionally not included in `db:init` because it can rewrite development data. After loading Catalog fixtures, `db:fixtures` runs the full Elasticsearch catalog reindex and starts Cart fixtures only if the reindex succeeds. This can take several minutes for large catalogs.

Start PostgreSQL and create the database if it does not exist yet:

```bash
docker compose up -d database
docker compose exec -T symfony-cli php bin/console doctrine:database:create --if-not-exists
docker compose exec -T symfony-cli php bin/console doctrine:migrations:status
```

Generate and apply migrations:

```bash
docker compose exec -T symfony-cli php bin/console make:migration
docker compose exec -T symfony-cli php bin/console doctrine:migrations:migrate --no-interaction
```

Quick database connection check:

```bash
docker compose exec -T symfony-cli php bin/console dbal:run-sql "SELECT 1"
```

Start the Symfony local web server:

```bash
docker compose up --build symfony-web
```

Open the app in your browser:

```text
http://localhost:8000
```

To stream production-mode web server logs, use:

```bash
docker compose logs -f symfony-web
```

### Run With Kubernetes

Kubernetes is deployed with the chart in `kubernetes/helm/symfony2026`. Compose keeps its bind mounts and existing workflows. Before deploying, synchronize reviewable Helm values with `npm run k8s:config:sync` and cluster-only Secrets with `npm run k8s:secrets:sync`; `npm run k8s:deploy` then loads local images when needed and runs Helm upgrade/install. Use `npm run k8s:deploy:manifests` to redeploy manifests without loading images already available to the cluster. See [Kubernetes deployment](kubernetes/README.md) for image builds, local kind and registry deployments, JWT bootstrap, setup Jobs, reindex, scaling, and the three independent Kubernetes monitoring dashboards: the primary Kubernetes view, a port of the original Docker dashboard, and a combined view. The Docker dashboard remains separate.

<!-- plantuml src="symfony/docs/plantuml/kubernetes/deployment-dependencies.puml" alt="Kubernetes deployment dependencies" out="symfony/docs/images/plantuml/kubernetes/deployment-dependencies.png" -->
![Kubernetes deployment dependencies](symfony/docs/images/plantuml/kubernetes/deployment-dependencies.png)
<!-- /plantuml -->

## Application Workflows

### Admin Moderation and Notifications

News status changes are managed through EasyAdmin, not through a public API endpoint. Because of that, the status-change workflow is described here instead of being modeled as a Swagger operation.

When a news item is created with the `on_moderation` status, or when an existing news item changes from another status to `on_moderation`, a Doctrine listener queues that news item until the database flush is complete. After the flush, the notifier loads administrators, builds a moderation notification, sends an email with a link to the EasyAdmin edit page, and dispatches internal notifications through Symfony Notifier and Messenger.

The notification recipients are administrators resolved by the application, not recipients supplied by an API request. The notification API only lets authenticated users read, mark as read, and delete notifications that already belong to them.

### News Export and Batch Processing

Task 5 adds an administrator-driven news export workflow that prepares CSV files through Messenger, RabbitMQ, and S3-compatible storage. Administrators start an export from EasyAdmin for selected news items or for the full news set. The application creates a `MessengerBatch` and a linked `NewsExport`, dispatches one `ExportNewsMessage` per news item, and tracks aggregate progress in the batch table.

The export handler uses Symfony Messenger batch handling so several news messages are processed together. It loads news items in one query per batch chunk, writes ordered CSV chunk files to MinIO/S3, acknowledges successful jobs, and keeps retries meaningful by not increasing the completed counter on retry. When all jobs are completed, the finalization message merges the chunk files into the final CSV export and removes temporary chunks.

<!-- plantuml src="symfony/docs/plantuml/news-export/pipeline.puml" alt="News export batch pipeline" out="symfony/docs/images/plantuml/news-export/pipeline.png" -->
![News export batch pipeline](symfony/docs/images/plantuml/news-export/pipeline.png)
<!-- /plantuml -->

<!-- plantuml src="symfony/docs/plantuml/news-export/components.puml" alt="News export components" out="symfony/docs/images/plantuml/news-export/components.png" -->
![News export components](symfony/docs/images/plantuml/news-export/components.png)
<!-- /plantuml -->

### Online Store Domain

[Storefront guide](symfony/docs/storefront.md) · [Project backlog](BACKLOG.md)

The project also includes an online store domain split across the main Symfony application and the Catalog service. The Catalog service owns products, catalog elements, prices, attributes, images, stock rows, and immutable product snapshots. Cart and Orders owns customer carts, order creation, order items, item prices, and authenticated order reads.

Checkout deducts stock through the Catalog gRPC inventory contract. During stock deduction, Catalog creates product snapshots and Cart and Orders stores only the referenced `productSnapshotId` on each `OrderItem`. Historical order responses must use these snapshots instead of current product data, so changing, disabling, repricing, or deleting the current product does not rewrite already placed orders.

Product snapshots are not exposed through a standalone public REST endpoint. Cart and Orders first authorizes the authenticated user against the requested order, collects snapshot IDs only from that order's items, and then requests those snapshots from Catalog in one trusted gRPC batch call. Order item prices remain stored in `OrderItem`; snapshots preserve the historical product representation.

The current checkout implementation creates the order and leaves it in the `pending` status. Delivery and payment services are not implemented yet. Further order movement is planned as an asynchronous RabbitMQ/Messenger workflow: order-created messages will be consumed by payment and delivery handlers, and those handlers will advance order statuses after their own processing succeeds.

<!-- plantuml src="symfony/docs/plantuml/store-domain/relations.puml" alt="Online store domain relations" out="symfony/docs/images/plantuml/store-domain/relations.png" -->
![Online store domain relations](symfony/docs/images/plantuml/store-domain/relations.png)
<!-- /plantuml -->

<!-- plantuml src="symfony/docs/plantuml/store-domain/workflow.puml" alt="Online store workflow" out="symfony/docs/images/plantuml/store-domain/workflow.png" -->
![Online store workflow](symfony/docs/images/plantuml/store-domain/workflow.png)
<!-- /plantuml -->

### gRPC Contracts and Service Flows

Internal gRPC contracts are stored separately from generated PHP files and are documented in [grpc-contracts/README.md](grpc-contracts/README.md). The current Catalog contract source is [grpc-contracts/catalog/v1/inventory.proto](grpc-contracts/catalog/v1/inventory.proto).

Task 7 captures the backend service architecture, while Task 7.2 documents the Cart/Order integration work:

- Architecture task: [symfony/docs/task-7.md](symfony/docs/task-7.md)
- Cart/Order gRPC task: [symfony/docs/task-7.2.md](symfony/docs/task-7.2.md)
- Task 7.2 MR result EN: [symfony/docs/mr-task-7.2-en.md](symfony/docs/mr-task-7.2-en.md)
- Task 7.2 MR result RU: [symfony/docs/mr-task-7.2-ru.md](symfony/docs/mr-task-7.2-ru.md)
- Catalog service entities EN: [catalog-service/docs/entities-summary-en.md](catalog-service/docs/entities-summary-en.md)
- Catalog service entities RU: [catalog-service/docs/entities-summary-ru.md](catalog-service/docs/entities-summary-ru.md)
- Catalog service tables EN: [symfony/docs/catalog-service-tables-en.md](symfony/docs/catalog-service-tables-en.md)
- Catalog service tables RU: [symfony/docs/catalog-service-tables-ru.md](symfony/docs/catalog-service-tables-ru.md)

<!-- plantuml src="symfony/docs/plantuml/grpc-contracts/order-snapshot-flow.puml" alt="Order product snapshot gRPC flow" out="symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png" -->
![Order product snapshot gRPC flow](symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png)
<!-- /plantuml -->

### Elasticsearch Catalog Indexing

Catalog Service keeps the derived Elasticsearch product index synchronized from PostgreSQL through a transactional outbox, Symfony Messenger, and a durable RabbitMQ queue. Incremental messages contain only a `CatalogElement` ID; the handler reads the latest complete aggregate and reuses the same document builder as full reindex. Duplicate delivery is safe, and failed messages remain available for retry.

Full reindex remains a separate recovery mechanism. Its orchestration pauses only the incremental Elasticsearch worker while business writes, outbox capture, and RabbitMQ delivery continue. After validation and atomic `products` alias switching, the accumulated messages converge the new index to current PostgreSQL state. On failure, the old alias remains active and incremental processing resumes safely.

The screenshot below records a successful full rebuild of a catalog containing one million products. Every document was indexed without a bulk-item failure, the document-count validation passed, and the alias was switched to the new index.

| Result | Value |
|---|---:|
| Processed | `1,000,000` |
| Indexed | `1,000,000` |
| Failed | `0` |
| Average rate | approximately `1,792 docs/s` |
| Elapsed time | `00:09:18` |
| Alias switched | `yes` |

![Elasticsearch full reindex of one million products](catalog-service/docs/images/reindex-result.png)

*Verified full reindex result for one million catalog products.*

For incremental indexing, outbox/RabbitMQ recovery, coordinated full reindex, validation, and rollback instructions, see the [product catalog Elasticsearch indexing runbook](catalog-service/docs/elasticsearch-reindex.md).

## API and Authentication

### API Documentation

API documentation for `api/v1` is generated automatically at runtime by the Symfony app.

- OpenAPI format: `3.0.0`
- Symfony bundle: `nelmio/api-doc-bundle` `v5.9.5`
- Attribute parser: `zircote/swagger-php` `5.8.3`
- UI renderer: `Swagger UI` `v7.0.0`

Available endpoints:

```text
http://localhost:8000/api/v1/doc
http://localhost:8000/api/v1/doc.json
```

The documentation includes only routes that match `^/api/v1`. EasyAdmin screens and internal side effects, such as the news moderation notification workflow, are not separate Swagger operations.

### JWT Authentication

JWT authentication is configured for the API and uses key files stored in `symfony/config/jwt`.

Login attempts are rate-limited: up to `5` failed requests per `15 minutes` for `POST /api/v1/auth/login`.

Browser clients can receive both the access JWT and the refresh token through `HttpOnly` cookies. Trusted origins for stateless CSRF validation are configured through `CSRF_TRUSTED_ORIGINS`; origins allowed by CORS are configured through the `CORS_ALLOW_ORIGIN` regular expression shared by all Symfony services.

Authentication stack used in this project:
- `symfony/security-bundle` provides the firewall system, access control, user provider integration, and the custom login authenticator entry point
- `lexik/jwt-authentication-bundle` `v3.2.0` issues and validates access JWTs, reads them from the `Authorization` header or `AUTH_TOKEN` cookie, and can automatically set the access-token cookie
- `gesdinet/jwt-refresh-token-bundle` `v2.0.0` implements the refresh-token flow, stores refresh tokens through Doctrine, rotates them, and exposes console commands for cleanup and revoke
- `symfony/rate-limiter` `v8.0.8` is used by `login_throttling` to limit failed login attempts
- `symfony/validator` validates the login DTO fields such as `email`, `password`, and `turnstileToken`
- `pixelopen/cloudflare-turnstile-bundle` validates the Cloudflare Turnstile token before password authentication continues
- `nelmio/cors-bundle` `v2.6.1` adds CORS headers for cross-origin frontend requests with `credentials: include`
- `doctrine/orm` persists refresh tokens in the database and lets them be managed through migrations and cleanup commands
- `nelmio/api-doc-bundle` and `zircote/swagger-php` document the authentication endpoints in Swagger/OpenAPI

Before generating the keypair, set `JWT_PASSPHRASE` in `app/.env.local`:

```env
JWT_PASSPHRASE=!ChangeMe!
```

For browser security, also set the trusted CSRF origins as a comma-separated list and the allowed CORS origins as a regular expression:

```env
CSRF_TRUSTED_ORIGINS=http://localhost:3000
CORS_ALLOW_ORIGIN='^https?://(localhost|127\.0\.0\.1)(:[0-9]+)?$'
```

For the first admin bootstrap, set:

```env
APP_ADMIN_LOGIN=admin@example.com
APP_ADMIN_PASSWORD=!ChangeMeAdmin!
```

Then synchronize the admin user:

```bash
docker compose exec -T symfony-cli php bin/console app:user:sync-admin
```

How it works:
- if the user with `APP_ADMIN_LOGIN` does not exist, the command creates it with `ROLE_ADMIN`
- if the user already exists, the command keeps the account and resets the password from `APP_ADMIN_PASSWORD`
- the login value is stored in the `email` field because the current security flow authenticates by email and password

Then initialize the JWT keypair:

```bash
docker compose exec -T symfony-cli bash bin/init-jwt
```

Available authentication endpoints:

```text
POST http://localhost:8000/api/v1/auth/login
POST http://localhost:8000/api/v1/auth/refresh
GET  http://localhost:8000/api/v1/auth/me
```

Login request example:

```bash
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"user@example.com","password":"password123","turnstileToken":"<turnstile_token>"}'
```

Refresh request example:

```bash
curl -i -X POST http://localhost:8000/api/v1/auth/refresh \
  -H 'Cookie: refresh_token=<refresh_token>'
```

Cleanup invalid refresh tokens:

```bash
docker compose -f app/docker-compose.yml exec -T symfony-cli php bin/console gesdinet:jwt:clear
```

Example cron entry for periodic cleanup:

```cron
0 * * * * cd /home/ivan/symfony2026 && docker compose -f app/docker-compose.yml exec -T symfony-cli php bin/console gesdinet:jwt:clear
```

Cross-origin CORS preflight example:

```bash
curl -i -X OPTIONS http://localhost:8000/api/v1/auth/login \
  -H 'Origin: http://localhost:3000' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type'
```

What to verify:
- the login request includes a valid `turnstileToken` obtained from Cloudflare Turnstile on the frontend
- the login response includes `Set-Cookie` for both `AUTH_TOKEN` and the refresh token cookie
- the refresh response issues a new access token and rotates the refresh token
- expired and invalid refresh tokens can be removed with `gesdinet:jwt:clear`
- cross-origin responses include `Access-Control-Allow-Origin` with the exact frontend origin
- cross-origin responses include `Access-Control-Allow-Credentials: true`
- browser requests use `credentials: 'include'`
- same-origin Swagger requests may work without any CORS headers, which is expected
- on local plain `http`, browsers may reject `SameSite=None` + `Secure` cookies

### API Endpoints

The API Gateway table below describes the external public API surface exposed to REST/HTTP clients. It is generated from the Gateway OpenAPI contract.

#### API Gateway Public API

<!-- START api-endpoints service=api-gateway locale=en sourceType=file source=symfony/public/api-gateway/openapi.json -->
| Method | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/v1/auth/csrf` | Issue CSRF token for auth endpoints |
| `POST` | `/api/v1/auth/login` | Authenticate user and issue JWT token |
| `POST` | `/api/v1/auth/logout` | Logout current user |
| `GET` | `/api/v1/auth/me` | Get current authenticated user |
| `POST` | `/api/v1/auth/refresh` | Refresh JWT access token |
| `GET` | `/api/v1/cart` | Get current cart |
| `DELETE` | `/api/v1/cart` | Clear current cart |
| `POST` | `/api/v1/cart/items` | Add cart item |
| `PATCH` | `/api/v1/cart/items/{itemId}` | Update cart item |
| `DELETE` | `/api/v1/cart/items/{itemId}` | Delete cart item |
| `GET` | `/api/v1/catalog/elements` | List catalog elements |
| `GET` | `/api/v1/catalog/elements/{id}` | Get catalog element |
| `GET` | `/api/v1/catalog/media/{key}` | Get a catalog product photograph |
| `HEAD` | `/api/v1/catalog/media/{key}` | Get catalog photograph headers |
| `GET` | `/api/v1/catalog/sections` | List active catalog sections |
| `GET` | `/api/v1/catalog/sections/{id}` | Get catalog section |
| `GET` | `/api/v1/news` | Paginated list of news. |
| `GET` | `/api/v1/news/{slug}` | News item. |
| `GET` | `/api/v1/notification` | Paginated list of current user notifications. |
| `DELETE` | `/api/v1/notification` | Current user notifications deleted. |
| `GET` | `/api/v1/notification/{id}` | Notification item. |
| `DELETE` | `/api/v1/notification/{id}` | Notification deleted. |
| `PATCH` | `/api/v1/notification/{id}/read` | Notification marked as read. |
| `GET` | `/api/v1/orders` | List orders |
| `POST` | `/api/v1/orders` | Create order |
| `GET` | `/api/v1/orders/{orderId}` | Get order |
| `POST` | `/api/v1/orders/{orderId}/cancel` | Cancel order |
| `GET` | `/api/v1/ping` | Ping API v1 |
| `GET` | `/api/v1/stores` | List active stores |
| `GET` | `/api/v1/stores/{id}` | Get store |
<!-- END api-endpoints service=api-gateway locale=en -->

The service tables below describe internal service endpoints generated from each service OpenAPI contract.

#### Symfony API

<!-- START api-endpoints service=symfony locale=en sourceType=docker source=symfony-cli -->
| Method | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/v1/auth/csrf` | Issue CSRF token for auth endpoints |
| `POST` | `/api/v1/auth/login` | Authenticate user and issue JWT token |
| `POST` | `/api/v1/auth/logout` | Logout current user |
| `GET` | `/api/v1/auth/me` | Get current authenticated user |
| `POST` | `/api/v1/auth/refresh` | Refresh JWT access token |
| `GET` | `/api/v1/news` | Paginated list of news. |
| `GET` | `/api/v1/news/{slug}` | News item. |
| `GET` | `/api/v1/notification` | Paginated list of current user notifications. |
| `DELETE` | `/api/v1/notification` | Current user notifications deleted. |
| `GET` | `/api/v1/notification/{id}` | Notification item. |
| `DELETE` | `/api/v1/notification/{id}` | Notification deleted. |
| `PATCH` | `/api/v1/notification/{id}/read` | Notification marked as read. |
| `GET` | `/api/v1/ping` | Ping API v1 |
| `GET` | `/api/v1/users` | List users |
<!-- END api-endpoints service=symfony locale=en -->

#### Catalog Service API

[Shared fixture photographs, MinIO import and image URLs](catalog-service/docs/fixture-media.md).

<!-- START api-endpoints service=catalog locale=en sourceType=docker source=catalog-cli -->
| Method | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/catalog/elements` | List catalog elements |
| `GET` | `/api/catalog/elements/{id}` | Get catalog element |
| `GET` | `/api/catalog/media/{key}` | Get a catalog product photograph |
| `HEAD` | `/api/catalog/media/{key}` | Get catalog photograph headers |
| `GET` | `/api/catalog/sections` | List active catalog sections |
| `GET` | `/api/catalog/sections/{id}` | Get catalog section |
| `GET` | `/api/stores` | List active stores |
| `GET` | `/api/stores/{id}` | Get store |
<!-- END api-endpoints service=catalog locale=en -->

#### Cart Service API

<!-- START api-endpoints service=cart locale=en sourceType=docker source=cart-cli -->
| Method | Path | Summary |
| --- | --- | --- |
| `GET` | `/api/cart` | Get current cart |
| `DELETE` | `/api/cart` | Clear current cart |
| `POST` | `/api/cart/items` | Add cart item |
| `PATCH` | `/api/cart/items/{itemId}` | Update cart item |
| `DELETE` | `/api/cart/items/{itemId}` | Delete cart item |
| `GET` | `/api/orders` | List orders |
| `POST` | `/api/orders` | Create order |
| `GET` | `/api/orders/{orderId}` | Get order |
| `POST` | `/api/orders/{orderId}/cancel` | Cancel order |
<!-- END api-endpoints service=cart locale=en -->

## Monitoring and Performance

### Monitoring and Load Testing

The production-oriented Docker environment includes Prometheus and Grafana for monitoring the API Gateway, application services, PostgreSQL databases, PHP-FPM pools, and host resources. Metrics are collected through Node Exporter, Nginx VTS Exporter, PostgreSQL Exporter, and PHP-FPM Exporter. For `symfony-web`, `catalog-web`, and `cart-web`, the PHP-FPM exporter publishes accepted connections; active, idle, total, and maximum-active process counts; listen queue size, capacity, and maximum; max-children hits and slow requests; per-process state, request duration, CPU, memory, and request count; uptime, health, and scrape failures.

The Grafana dashboard covers request rate, HTTP statuses and errors, p50/p95/p99 latency, CPU and memory usage, filesystem and disk activity, network traffic, and PostgreSQL operations. Its PHP-FPM panel currently visualizes active, idle, and total processes plus the listen queue per service. Load scenarios are executed with k6 against the public API Gateway and include catalog browsing, cart operations, checkout, and mixed traffic.

![Grafana monitoring dashboard](docs/images/task-8-monitoring-overview.png)

#### Current Performance Baseline

After the latest application and infrastructure optimizations, the recorded stable load-test baseline averages approximately **1,750 requests/s** with `PHP_FPM_MAX_CHILDREN=120` for the measured run. This is the current recorded stable result on the test infrastructure used for that run, not an absolute maximum or a general capacity limit of the system.

The Grafana capture shows a last displayed external HTTP 4xx/5xx rate of **0.00287%**, calculated over a rolling 5-minute window; this is not the overall k6 run error rate. API Gateway and Symfony throughput remained aligned near the approximately 1.7k RPS plateau, while application p50/p95/p99 latency trends remained stable after the load ramp. Grafana correlates these signals with CPU and system load and the PHP-FPM process and listen-queue metrics described above.

![Current stable load-test throughput](<docs/images/task 10.png>)

This cropped capture shows per-endpoint RPS (top left), total incoming RPS (top right), CPU utilization (bottom left), and Gateway vs Symfony RPS (bottom right). Around 16:30, total traffic rises from roughly 1.5k to a plateau near 1.7k RPS; the Gateway and Symfony lines remain close while CPU load stays broadly level on the plateau. The capture alone does not establish why the lines drop at its right edge.

[Open the full Grafana load-test dashboard capture](<docs/images/test dashboard-1790239018436.png>)

Dashboard guide:

| Signal | Grafana panel | What to look for |
| --- | --- | --- |
| Total throughput | `Total Incoming RPS` | Overall request rate entering through Nginx, calculated with `rate(...[5m])`. |
| Endpoint throughput | `Endpoints requests RPS` | Request rate split by API endpoint. |
| Gateway vs application | `Gateway RPS vs Symfony RPS` | Whether traffic observed at the Gateway reaches Symfony at a comparable rate. |
| Errors | `Errors API Gateway` | Percentage of external HTTP 4xx/5xx responses over a rolling 5-minute window; the gauge shows the last available value. |
| Latency | `Latency P50 / P95 / P99`, `Latency By Endpoint` | Application histogram percentiles and per-endpoint p95 over 5 minutes, not client-side k6 latency. |
| PHP-FPM capacity | `web php fpm workers` | Active, idle, and total processes and `listen_queue` for each web service. |
| Infrastructure | CPU, system load, memory, swap, disk, filesystem, network, and PostgreSQL panels | Resource pressure correlated with throughput and latency. |

On the stable interval, the capture suggests application latency of approximately **p50 ≈ 20 ms, p95 ≈ 45 ms, and p99 ≈ 60–65 ms**. These are visual estimates from the thickness of individual stacked areas, not exact exported measurements or client-side k6 latency. Both latency panels currently stack their series: the height of an upper boundary is cumulative, not an individual percentile. Use the live dashboard tooltip for individual values.

In the PHP-FPM panel, `listen_queue` is the number of requests waiting for a free worker. A growing queue combined with no idle processes indicates pool saturation. Zero values mean no queue was observed at collection times; short queues between samples are still possible.

Connection optimizations include persistent PostgreSQL PDO connections in `prod` across Symfony, Catalog, and Cart, persistent Redis connections for application caches and metrics, and Nginx–PHP-FPM FastCGI keepalive. The integrated Elasticsearch client uses PHP 8.5's `curl_share_init_persistent()` to retain its cURL connection pool and DNS cache across requests within a worker process. These settings reduce repeated connection setup; they do not establish a separate measured speedup for each optimization. [Implementation notes](symfony/docs/mr-task-10-en.md#2026-09-24--persistent-connections-and-latency-estimates).

#### Elasticsearch Delivery and Measured Progress

Task 10 delivered a selectable Elasticsearch catalog reader (search, filtering, sorting, pagination, and exact counts) while PostgreSQL remains the source of truth. Changes reach the index through a transactional outbox and RabbitMQ. A [verified full reindex](catalog-service/docs/elasticsearch-reindex.md#verified-result) processed **1,000,000 products in 00:09:18** at approximately **1,792 documents/s**, with **0 indexing failures** and a successful alias switch. This is indexing throughput, not HTTP RPS.

The measured application progression is **525.54 requests/s** in the Task 9 mixed-load k6 run and the later stable baseline of approximately **1,750 requests/s** shown above. These runs are not a controlled PostgreSQL-versus-Elasticsearch comparison: the later result reflects multiple application and infrastructure changes, and its saved evidence does not establish which catalog read model was active. An Elasticsearch-specific speedup therefore cannot be quantified from these results. [Task 10 implementation record](symfony/docs/mr-task-10-en.md#2026-09-24--elasticsearch-delivery-and-measured-results).

#### Task 9 Performance Result

[Detailed Task 9 performance notes](symfony/docs/task-9.md) document the earlier optimization cycle and its test environment.

The Task 8 measurement of approximately **80 RPS** is retained as the initial reference point. It was obtained on an Intel Core i5 laptop with 8 GB RAM, while the API, databases, monitoring stack, and k6 shared one WSL host. Detailed baseline percentiles were not recorded, so this value is not a controlled before/after benchmark.

The final Task 9 mixed-load run was executed in the dedicated `load_test` profile on an Intel Core i9 machine with 64 GB RAM and a catalog of approximately 1 million products. The run used 300 virtual users (225 browsing, 60 shopping, and 15 checkout) for approximately five minutes. k6 completed 29,001 iterations and 159,646 HTTP requests at an average of **525.54 requests/s** with **0.00% HTTP failures**. Average request latency was **202.80 ms**, median latency was **169.55 ms**, p90 was **273.56 ms**, and p95 was **307.64 ms**. Grafana recorded approximately **643–678 gateway RPS** near the upper part of the run.

The latency dashboard must be interpreted per endpoint: catalog requests were approximately **200 ms**, while the value near **2 seconds** belongs to authorization traffic and is not catalog latency.

![Task 9 k6 mixed-load result](docs/images/k6-results.png)

![Task 9 Grafana request rate and CPU](docs/images/rps-results.png)

![Task 9 Grafana errors and latency](docs/images/grafana-latency.png)

The work introduced a shared multi-stage PHP build with separate production, development, and load-test targets; production OPcache and development Xdebug configuration; dedicated application Redis instances separated from Redis metrics storage; a production-like load-test environment; profiler and SQL-correlation tooling; and an optional catalog look-ahead pagination mode that fetches `limit + 1` rows and returns `hasNextPage` without running an exact total count. Supporting environment, restart, cache-reset, fixture, CORS/CSRF, Swagger, and diagnostics scripts were also aligned for repeatable testing.

The experiments showed that runtime and cache isolation remove avoidable application overhead, while skipping the exact catalog count materially reduces the common catalog-list path. The main remaining catalog bottleneck is PostgreSQL work for heavy `COUNT`, filtering, and aggregation queries. Further optimization belongs to a separate task that will introduce a specialized catalog read model/search engine based on Elasticsearch. Elasticsearch is intentionally not implemented as part of Task 9.

These figures demonstrate the achieved capacity on the final machine, but they are not a strict speedup ratio against the Task 8 result because the hardware and measurement detail differ. The application and load generator still shared one host, authorization remained the slowest observed endpoint group, CPU approached saturation during the high-load interval, and exact totals or complex filtered/aggregated catalog queries can still be expensive in PostgreSQL.

### Kubernetes Monitoring

The Kubernetes dashboards let you select Auth, Catalog, Cart, or **All**. PHP-FPM metrics follow individual Pods as replica counts change; application metrics kept in shared Redis are scraped once per service. The combined dashboard brings application traffic, gateway errors and latency, infrastructure, PostgreSQL, Pod health, CPU, and memory into one view:

![Combined Kubernetes Grafana dashboard with application, infrastructure, database, Pod, CPU, and memory panels](<docs/images/Symfony services _ Kubernetes _ Combined-1791129935393.png>)

Task 11 added independent HPA for Auth, Catalog, and Cart using each Pod's PHP-FPM listen queue through Prometheus Adapter. The current Helm target is 10 queued requests per Pod, with 1–20 replicas per service. The Grafana capture shows two load intervals, queue growth, more ready HTTP Pods, and Pod CPU/memory alongside Gateway traffic and latency. Its peak is visually near 1,400 RPS; this is a different time window from the Kibana view below and does not establish a k6 average or attribute each replica change to HPA. [HPA configuration](kubernetes/README.md#http-horizontal-autoscaling) and [Task 11 observations](symfony/docs/task-11.md#implemented-hpa-and-load-observations) give the details.

![Task 11 Kubernetes Grafana capture with Gateway RPS, latency, PHP-FPM queues, Pods and resources](<symfony/docs/images/11 task Symfony services _ Kubernetes _ Combined-1793541598970.png>)

Task 11 also implemented centralized HTTP log analysis for Kubernetes `prod` and `load-test`: Nginx → Filebeat → dedicated Elasticsearch Logs → Kibana Logs. The saved four-panel Kibana dashboard for **1 November 2026, 18:31–18:44** shows Gateway access records/s, latency distribution, maximum request duration by source, and individual 2xx/4xx/5xx code frequencies. Its sustained rate near **1,400 records/s** is a log observation, not final k6 throughput or an application ceiling. Time, status, service, and `request_id` filters help inspect individual errors and slow requests around RPS changes. [Kibana dashboard and workflow](symfony/docs/task-11.md#centralized-http-logs-and-kibana-dashboard) and [logging setup](kubernetes/README.md#nginx-request-logs) provide the details.

In a later **4 November 2026** interval, after the Go proxy connection limit was raised from its initial `maxConnections = 32` and k6 VUs were increased, Gateway logs show roughly **1,300–1,500 completed requests/s**, with isolated higher peaks. The additional observations indicate rising latency and a throughput plateau under higher concurrency. A count near **4,000** in Kibana's latency histogram represents records in a request-duration bucket, not RPS or concurrent requests. The limiting component and the change's isolated performance effect remain unconfirmed; further gains need a separate bottleneck investigation. [Additional run and evidence limits](symfony/docs/task-11.md#additional-run-with-higher-concurrency).

![Task 11 Kibana dashboard showing Gateway log-derived RPS, latency and HTTP status distribution](<symfony/docs/images/11 task kuber RPS.png>)

The following close-ups show the added resource views:

![Kubernetes Grafana: Top 15 Pods by CPU and memory usage relative to limits by service and Pod](<docs/images/new grafana charts.png>)

The screenshot shows the CPU graph with a Top 15 selection. The current **CPU by Pod** panel defaults to **CPU Pod limit = All**, which sums all matching labeled Pods across the selected namespaces; choose **15** to restore the Top 15 view. Neither mode represents total cluster CPU. The service memory graph compares each application's total usage with its total memory limit. The Pod graph exposes individual Pods across all namespaces, which helps locate a replica or system Pod approaching its limit.

![Kubernetes Grafana: memory usage relative to limits by service and container](<docs/images/new grafana charts2.png>)

The service/container graph separates, for example, `catalog / nginx` from `catalog / php` and aggregates replicas of each container type. Each percentage is the sum of memory used divided by the sum of positive memory limits for the matching containers. Containers without a positive limit do not appear in this ratio.

| During a demo or k6 run, ask… | Open… | Decide… |
|---|---|---|
| Which Pod is using the most CPU? Is one replica different? | **CPU by Pod** across selected namespaces (**CPU Pod limit** defaults to **All**, or choose **15**), then **CPU cores by Pod** for the chosen service. | Whether load is shared between replicas or concentrated in one Pod. CPU values are actual cores; the stacked sum is not whole-cluster CPU. |
| Is the service or a particular container approaching its memory limit? | **Memory usage / limit by service**, then **by service and container**, then **by Pod**. | Whether pressure is shared across replicas or comes from one container type or Pod. The service/container view keeps `catalog / php` and `catalog / nginx` separate. |
| Are resource settings and horizontal scaling working under load? | Compare CPU cores and memory-limit percentages with configured requests/limits; watch **HTTP Pods: running / ready**, **Pod lifecycle**, and PHP-FPM queue. | Size resources for measured load, then verify that HPA adds ready replicas and they share traffic. The current dashboards do not contain a CPU usage/request or usage/limit ratio panel. |

Start with service-wide symptoms, inspect the container type, and use Pod lines to find an outlier; use the live Grafana tooltip for exact values. [The Kubernetes monitoring guide](kubernetes/README.md#monitoring) explains the queries, aggregation levels, and k6/HPA workflow.

#### Performance and resource references

- [Hardware Performance Reference](docs/performance/hardware-benchmark.md) — server characteristics, benchmark procedure, and Sysbench/FIO results.
- [Kubernetes Resource Calibration](docs/performance/kubernetes-resource-calibration.md) — observed CPU usage under load and the corresponding Helm requests/limits.
- [Task 11 load testing and monitoring results](symfony/docs/task-11.md) — measured observations, logging workflow, limits of the evidence, and the next investigation.

## Development History

### Tasks

#### `Task 1`: Swagger setup and baseline News API preparation - done
- Brief info: Launch Swagger/OpenAPI documentation and prepare the first versioned News API endpoints.
- Task file: [symfony/docs/task-1.md](symfony/docs/task-1.md)
- Merge Request 1: <https://github.com/ivanserg0692/symfony2026/pull/1>
#### `Task 2`: JWT authentication and authorization endpoints - done
- Brief info: Add JWT login, refresh, current-user endpoints, cookie support, rate limiting, and protected route access.
- Merge Request 2: <https://github.com/ivanserg0692/symfony2026/pull/2>
- Task file: [symfony/docs/task-2.md](symfony/docs/task-2.md)
- MR result: [symfony/docs/mr-task-2.md](symfony/docs/mr-task-2.md)
#### `Task 3`: Add access control for the News API - done
- Brief info: Define public and protected News API routes with role-based access rules and proper authorization errors.
- Merge Request 3: <https://github.com/ivanserg0692/symfony2026/pull/3>
- Task file: [symfony/docs/task-3.md](symfony/docs/task-3.md)
- MR result (EN): [symfony/docs/mr-task-3-en.md](symfony/docs/mr-task-3-en.md)
- MR result (RU): [symfony/docs/mr-task-3-ru.md](symfony/docs/mr-task-3-ru.md)
#### `Task 4`: Add email and internal notifications - done
- Brief info: Introduce internal user notifications, an email channel, notification API endpoints, and moderation alerts.
- Merge Request 4: <https://github.com/ivanserg0692/symfony2026/pull/4>
- Task file: [symfony/docs/task-4.md](symfony/docs/task-4.md)
- MR result (EN): [symfony/docs/mr-task-4-en.md](symfony/docs/mr-task-4-en.md)
- MR result (RU): [symfony/docs/mr-task-4-ru.md](symfony/docs/mr-task-4-ru.md)
#### `Task 5`: Export news to S3 through a queue - done
- Brief info: Build asynchronous news export through Symfony Messenger, RabbitMQ, and MinIO/S3-compatible storage.
- Merge Request 5: <https://github.com/ivanserg0692/symfony2026/pull/5>
- Task file: [symfony/docs/task-5.md](symfony/docs/task-5.md)
- MR result (EN): [symfony/docs/mr-task-5-en.md](symfony/docs/mr-task-5-en.md)
- MR result (RU): [symfony/docs/mr-task-5-ru.md](symfony/docs/mr-task-5-ru.md)
#### `Task 6`: Refine frontend application for the existing API - done
- Brief info: Create a separate React/Next.js/refine frontend that consumes the existing Symfony `/api/v1` HTTP API.
- Backend Merge Request 6: <https://github.com/ivanserg0692/symfony2026/pull/6>
- Frontend Merge Request 6: <https://github.com/ivanserg0692/symfony2026-frontend/pull/1>
- Task file: [symfony/docs/task-6.md](symfony/docs/task-6.md)
- MR result (EN): [symfony/docs/mr-task-6-en.md](symfony/docs/mr-task-6-en.md)
- MR result (RU): [symfony/docs/mr-task-6-ru.md](symfony/docs/mr-task-6-ru.md)
#### `Task 7`: Backend service architecture with nginx API Gateway, main Symfony service, and internal gRPC - completed
- Brief info: Document and complete the backend architecture with nginx as the REST gateway and gRPC reserved for internal service calls.
- Backend Merge Request 7: <https://github.com/ivanserg0692/symfony2026/pull/7>
- Frontend Merge Request 7: TBD
- Task file: [symfony/docs/task-7.md](symfony/docs/task-7.md)
- MR result (EN): [symfony/docs/mr-task-7-en.md](symfony/docs/mr-task-7-en.md)
- MR result (RU): [symfony/docs/mr-task-7-ru.md](symfony/docs/mr-task-7-ru.md)
##### `Task 7.1`: Develop Catalog Service and Order/Cart Service backend services - completed
- Brief info: Split catalog and cart/order responsibilities into dedicated backend services with REST entrypoints and internal gRPC contracts.
- Backend Merge Request 7.1: <https://github.com/ivanserg0692/symfony2026/pull/9>
- Frontend Merge Request 7.1: TBD
- Task file: [symfony/docs/task-7-1.md](symfony/docs/task-7-1.md)
- MR result (EN): [symfony/docs/mr-task-7-1-en.md](symfony/docs/mr-task-7-1-en.md)
- MR result (RU): [symfony/docs/mr-task-7-1-ru.md](symfony/docs/mr-task-7-1-ru.md)
##### `Task 7.2`: Complete Cart/Order endpoints that require gRPC integrations - completed
- Brief info: Complete Cart/Order flows that need Catalog Service data through internal gRPC checks and product snapshots.
- Backend Merge Request 7.2: <https://github.com/ivanserg0692/symfony2026/pull/10>
- Frontend Merge Request 7.2: TBD
- Task file: [symfony/docs/task-7.2.md](symfony/docs/task-7.2.md)
- MR result (EN): [symfony/docs/mr-task-7.2-en.md](symfony/docs/mr-task-7.2-en.md)
- MR result (RU): [symfony/docs/mr-task-7.2-ru.md](symfony/docs/mr-task-7.2-ru.md)
- gRPC contracts: [grpc-contracts/README.md](grpc-contracts/README.md)
- Testing documentation: [TESTING.md](TESTING.md)
- Order snapshot flow diagram: [symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png](symfony/docs/images/plantuml/grpc-contracts/order-snapshot-flow.png)
##### `Task 7.3`: Implement the external API Gateway for the public REST/HTTP contract - completed
- Brief info: Implement nginx API Gateway as the only external REST/HTTP entrypoint and keep service OpenAPI endpoints internal.
- Backend Merge Request 7.3: https://github.com/ivanserg0692/symfony2026/pull/11
- Frontend Merge Request 7.3: TBD
- Task file: [symfony/docs/task-7.3.md](symfony/docs/task-7.3.md)
- MR result (EN): [symfony/docs/mr-task-7.3-en.md](symfony/docs/mr-task-7.3-en.md)
- MR result (RU): [symfony/docs/mr-task-7.3-ru.md](symfony/docs/mr-task-7.3-ru.md)

#### `Task 8`: Monitoring and load testing for the online store - completed
- Brief info: Implement Prometheus, Grafana, and k6 coverage for application, gateway, database, gRPC, and system metrics.
- Backend Merge Request 8: <https://github.com/ivanserg0692/symfony2026/pull/12>
- Frontend Merge Request 8: TBD
- Task file: [symfony/docs/task-8.md](symfony/docs/task-8.md)
- MR result (EN): [symfony/docs/mr-task-8-en.md](symfony/docs/mr-task-8-en.md)
- MR result (RU): [symfony/docs/mr-task-8-ru.md](symfony/docs/mr-task-8-ru.md)

#### `Task 9`: Application performance optimization, RPS improvement, and PHP environment tuning - completed
- Brief info: Reached 525.54 average requests/s with 0.00% HTTP failures in the final mixed-load run; identified heavy PostgreSQL `COUNT`, filtering, and aggregations as the main remaining catalog bottleneck and deferred the Elasticsearch read model to a separate task.
- Backend Merge Request 9: <https://github.com/ivanserg0692/symfony2026/pull/13>
- Frontend Merge Request 9: TBD
- Task file: [symfony/docs/task-9.md](symfony/docs/task-9.md)
- MR result (EN): [symfony/docs/mr-task-9-en.md](symfony/docs/mr-task-9-en.md)
- MR result (RU): [symfony/docs/mr-task-9-ru.md](symfony/docs/mr-task-9-ru.md)

#### `Task 10`: Elasticsearch catalog read model for search, filtering, aggregations, and presets - done
- Brief info: Full and incremental indexing, a selectable Elasticsearch catalog reader, and load-test monitoring are implemented. The tracked `.env` selects Elasticsearch; the configuration fallback is Doctrine. Facets, presets, and the planned controlled PostgreSQL comparison are not documented as completed.
- Backend Merge Request 10: <https://github.com/ivanserg0692/symfony2026/pull/14>
- Frontend Merge Request 10: TBD
- Task file: [symfony/docs/task-10.md](symfony/docs/task-10.md)
- MR result (EN): [symfony/docs/mr-task-10-en.md](symfony/docs/mr-task-10-en.md)
- MR result (RU): [symfony/docs/mr-task-10-ru.md](symfony/docs/mr-task-10-ru.md)
- Product catalog full reindex runbook: [catalog-service/docs/elasticsearch-reindex.md](catalog-service/docs/elasticsearch-reindex.md)

#### `Task 11`: Kubernetes load testing and monitoring - documented
- Brief info: Task 11 implemented queue-based HPA for Auth, Catalog, and Cart and centralized Gateway/application HTTP logs through Filebeat, Elasticsearch Logs, and a four-panel Kibana dashboard. After increasing a Go proxy TCP connection limit from its initial 32 and raising k6 VUs, a later Kibana view shows roughly 1,500 completed Gateway requests/s, with signs of saturation as latency rose. The exact contribution of the limit change and the quantitative HPA benefit remain unverified. [Final load-test report](symfony/docs/task-11.md).
- Backend Merge Request 11: <https://github.com/ivanserg0692/symfony2026/pull/15>
- Task file: [symfony/docs/task-11.md](symfony/docs/task-11.md)
- MR result (EN): [symfony/docs/mr-task-11-en.md](symfony/docs/mr-task-11-en.md)
- MR result (RU): [symfony/docs/mr-task-11-ru.md](symfony/docs/mr-task-11-ru.md)

#### `Task 12`: Online store frontend development - done

- Brief info: The storefront includes a searchable catalog, product pages, guest and account carts, checkout, and order history. It integrates with the Symfony API and supports light and dark themes. [Frontend repository](https://github.com/ivanserg0692/symfony2026-frontend) · [Storefront guide](symfony/docs/storefront.md)
- Backend Merge Request 12: <https://github.com/ivanserg0692/symfony2026/pull/16>
- Frontend Merge Request 12: TBD
- Task file: [symfony/docs/task-12.md](symfony/docs/task-12.md)
- MR result (EN): [symfony/docs/mr-task-12-en.md](symfony/docs/mr-task-12-en.md)
- MR result (RU): [symfony/docs/mr-task-12-ru.md](symfony/docs/mr-task-12-ru.md)

### Changelog

#### 2026-04-16

- Added `GET /api/v1/news` list endpoint with pagination and sorting
- Added `ListQueryDto` for query mapping and Swagger schema description
- Added `Pagerfanta` for paginated News list responses
- Updated News query to join author data and serialize fields with `news:read` and `user:read` groups
- Expanded Swagger documentation for News list query parameters and response structure
- Added JWT authentication configuration and `/api/v1/auth/login`, `/api/v1/auth/me` endpoints
- Added `bin/init-jwt` bootstrap command for JWT key generation

#### 2026-04-10

- Added Swagger/OpenAPI support for `api/v1`
- Fixed the current API documentation stack in this README
- Added task description for Swagger launch and baseline News API preparation

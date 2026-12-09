# Time Bank Platform: Main Backend

The core REST API of a time-banking platform where users offer services to each other and pay with **time credits** instead of money. The platform is split into three services:

| Repository | Role | Stack |
|---|---|---|
| [Time-Bank-frontend](https://github.com/Yaren144/Time-Bank-frontend) | Web UI | React |
| **Time-Bank-main-backend** (this repo) | Users, services, requests, reviews, credits, admin API | Ruby on Rails (API mode), MySQL |
| [Time-Bank-payment-backend](https://github.com/Yaren144/Time-Bank-payment-backend) | Buying time credits (simulated payment service) | Ruby on Rails, MySQL |

## Features

- **Authentication:** registration and login with `bcrypt` password hashing and **JWT** tokens (HS256)
- **Services:** create, list, update and delete the services you offer, with a category and a price in credits
- **Request workflow:** request a service → the provider can accept / reject → the requester can cancel → complete
- **Credits and transactions:** credit transfers between users and a transaction history
- **Reviews** after a completed request, and **favorite providers** on the user profile
- **Role-based access control:** admin endpoints to activate/deactivate users and services, change roles, and view all transactions and balances
- **Service-to-service call:** the payment backend adds purchased credits through `POST /add_credits`, protected by a shared API token compared in constant time

## Data Model

`User` → offers many `Service`s · `ServiceRequest` links a requester to a service and tracks its status · `Transaction` records credits moving from a sender to a receiver · `Review` belongs to a completed request.

## Main Endpoints

| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register`, `POST /auth/login`, `DELETE /auth/logout` |
| Profile | `GET /profile`, `PATCH /profile`, `PATCH /profile/favorites` |
| Services | `GET/POST /services`, `GET/PATCH/DELETE /services/:id` |
| Requests | `POST /services/:id/requests`, `PATCH /requests/:id/accept \| reject \| cancel \| complete`, `GET /my-requests` |
| Reviews | `GET/POST /reviews` |
| Transactions | `GET /transactions` |
| Admin | `GET /admin/users`, `GET /admin/services`, `GET /admin/transactions`, `GET /admin/balances`, toggle and delete actions |
| Health | `GET /up` |

## Running Locally

Requirements: Ruby (see `.ruby-version`), MySQL.

```bash
bundle install
export DB_USERNAME=root            # defaults to root
export DB_PASSWORD=your_password
export MAIN_BACKEND_API_TOKEN=a_shared_secret   # must match the payment backend
bin/rails db:create db:migrate db:seed
bin/rails server -p 3000
```

Run the tests with `bin/rails test`.

## Notes and Next Steps

- Built as a learning project to practise REST API design, authentication and role-based authorization in Rails.
- Planned: containerize all three services with Docker Compose and deploy them to AWS.

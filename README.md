# Expense Manager

A full-stack personal expense tracking application built with React, Java and Spring Boot. It supports recording expenses, editing records and visualizing spending by category and month.

[Hosted frontend](https://expense-manager-tau-coral.vercel.app) · Hosted backend configuration is required for live data.

## Features

- Create, edit, delete and list expense records.
- View expenses by category or date range.
- Calculate monthly totals and category-wise spending.
- Visualize spending using charts.

## Technology

| Layer | Stack |
|---|---|
| Frontend | React, Chart.js, Tailwind CSS, Axios |
| Backend | Java 21, Spring Boot 3.5, REST APIs, Maven |
| Database | MongoDB |
| Deployment | Vercel frontend; backend Dockerfile included |

## Architecture

React UI → REST API → ExpenseController → ExpenseService → ExpenseRepository → MongoDB

## Run locally

Install Java 21, Maven (or use the included Maven wrapper), Node.js and npm. Provision a MongoDB database.

1. Clone the repository.
2. From `expensemanager/`, set the environment variable `MONGODB_URI` to your MongoDB connection URI. Do not commit credentials.
3. Run `./mvnw spring-boot:run` (Windows: `mvnw.cmd spring-boot:run`).
4. In another terminal, open `expense-frontend/`, run `npm ci`, then `npm start`.
5. Open the React application at http://localhost:3000.

The backend listens on port 8080 by default. For deployment, set the frontend environment variable `REACT_APP_API_URL` to the public backend base URL before building, and set backend `APP_ALLOWED_ORIGIN` to the deployed frontend origin. Copy `expense-frontend/.env.example` for local configuration if needed.

## API overview

| Method | Endpoint |
|---|---|
| GET, POST | /api/expenses |
| PUT, DELETE | /api/expenses/{id} |
| GET | /api/expenses/category/{category} |
| GET | /api/expenses/date?start=YYYY-MM-DD&end=YYYY-MM-DD |
| GET | /api/expenses/total?month=MM&year=YYYY |
| GET | /api/expenses/category-total |

## Limitations and next steps

This is a learning project, not a production financial service. User authentication, per-user isolation, input validation, monetary precision and expanded automated tests are planned. Use sample data only. The frontend and backend must be configured for the same API origin when deployed.

## Author

[Hitesh Mhatre](https://github.com/hiteshmhatre25)

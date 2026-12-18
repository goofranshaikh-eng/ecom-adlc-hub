# app

Backend only: catalog, cart, checkout, payment, order, and identity services in this one repo. Each service owns its own data and exposes its HTTP API through Swagger. No storefront and no UI.

- Base branch: `main`
- Remote: `https://github.com/goofranshaikh-eng/ecom-microservice.git`
- Test: ``
- Lint: ``

## Stack

- Language: Python 3.12 for identity, catalog, cart, checkout, and payment
- Framework: FastAPI for those five services. Each exposes Swagger at its own /docs
- Database: MongoDB. One database per service. No shared database
- Order service exception: Node.js, its own MongoDB database, its own HTTP API and Swagger
- Layout: one directory per service inside this repo (identity, catalog, cart, checkout, payment, order)
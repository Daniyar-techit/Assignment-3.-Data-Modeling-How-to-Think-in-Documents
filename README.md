# Food Delivery Platform — MongoDB Data Modeling (Assignment 3)

Repository for the semester project on **Food Delivery Platform** (Topic 2), designed using the MongoDB document modeling methodology.

## Repository Structure

```text
├── docs/
│   └── a3/
│       ├── erd.svg          # Conceptual Entity-Relationship Diagram
│       └── crd.svg          # MongoDB Collection Relationship Diagram
├── data/
│   └── samples/
│       ├── restaurants.json
│       ├── menu_items.json
│       ├── customers.json
│       ├── couriers.json
│       └── orders.json
└── README.md
```

## Collections

1. **`restaurants`** — Partner restaurants with embedded address/GeoJSON location and computed rating/order statistics.
2. **`menu_items`** — Menu catalog items referencing `restaurants` with an Extended Reference (`restaurant: {_id, name, isOpen}`).
3. **`customers`** — Customer profiles with bounded embedded delivery `addresses[]` (1–5 per customer).
4. **`couriers`** — Delivery couriers with real-time `currentLocation` (GeoJSON Point) and `status`.
5. **`orders`** — Historical and active orders with embedded item snapshots (`items[]`), pricing breakdown, bounded `statusHistory[]`, and Extended References to customer, restaurant, and courier.

## Usage

Import any sample document into MongoDB Compass or via `mongoimport`:

```bash
mongoimport --db food_delivery --collection restaurants --file data/samples/restaurants.json
```

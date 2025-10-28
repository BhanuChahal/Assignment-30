# L1: Order Management Using MongoDB

## Files
- `orders.json` — sample data to import
- `queries.txt` — required Mongo shell commands to perform all tasks

## Quick Start (mongosh)
```javascript
use masai

// Import data (option A): copy the insertMany from queries.txt
// Import data (option B): from terminal using mongoimport
//   mongoimport --db masai --collection orders --file orders.json --jsonArray

// Then run each query from queries.txt in order.
```

## Compass Tips
- Create database `masai` and collection `orders`.
- Use "ADD DATA" → "Import JSON" and select `orders.json`.
- Use the "Filter" box for `find` queries (e.g., `{ order_status: "shipped" }`).
- For updates/deletes, switch to the "Aggregations/Modify" UI or run in Shell tab.

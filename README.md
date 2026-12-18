# Uber Streaming Lakehouse

Near-real-time ride-bookings pipeline on Databricks and Delta Lake, built on
the Kaggle "Uber ride bookings" dataset (Delhi NCR, 2024).

## The problem
A ride-hailing operator in Delhi NCR receives a steady stream of booking
events, but ops teams only see yesterday's numbers in spreadsheets.
Cancellations, unfulfilled requests, and demand spikes by area are noticed
hours late, and messy fields (text "null" values, malformed IDs,
status-dependent columns) make the metrics inconsistent.

## The approach
Booking events land continuously in a landing zone, are ingested
incrementally with Auto Loader, cleaned and quality-checked with failures
quarantined, and published as windowed business metrics. A scheduled job
runs the pipeline with failure alerts.

The source is a historical dataset replayed into the landing zone to simulate
live events. Processing uses triggered micro-batches (near real time). In
production, the source would be Kafka or Event Hubs, with the same
bronze/silver/gold logic.

## Architecture
![Architecture](docs/architecture.png)

## Business questions answered (gold layer)
1. Cancellation and no-driver rate by vehicle type per hour
   (customer vs driver cancellations split out)
2. Demand by pickup location per time window
3. Revenue and average ride distance by vehicle type and payment method
4. Average driver and customer ratings by vehicle type

## Repo structure
- `src/` – bronze, silver, and gold transformations
- `dags/` – orchestration
- `config/` – source definitions
- `tests/` – unit tests
- `docs/` – diagrams and notes

## Results
TBD

## How to run
TBD
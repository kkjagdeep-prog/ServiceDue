# ServiceDue

**A browser-based vehicle maintenance tracker.**

ServiceDue helps users keep vehicle details and service records together, estimate upcoming maintenance dates and mileage, and search their repair history.

## Features

- **Vehicle dashboard** — add, edit and remove vehicle profiles with owner, registration number, model, manufacturing year and current odometer reading.
- **Custom service intervals** — set maintenance intervals in kilometres and months for each vehicle.
- **Due-status estimates** — view whether a vehicle is up to date, due soon or overdue based on its most recently logged service and configured interval.
- **Service history** — record service date, odometer reading, service type, replaced parts and cost.
- **Repair search** — search past records by vehicle, owner, service type or parts, with vehicle/type filters and sorting.
- **CSV export** — export service-history records.
- **Local persistence** — save records in the browser using `localStorage`.
- **Theme preference** — switch between automatic, light and dark appearance.

## Technology

- HTML, CSS and vanilla JavaScript
- Browser `localStorage` for data persistence
- CSV export generated in the browser

## Run locally

No build step or package installation is required. From the repository root, run:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000).

## Data and privacy

Vehicle and service records are stored locally in the browser that is being used. The current implementation does not provide cloud synchronisation or automatic backup. Clearing browser site data, changing browsers or moving to another device may make those records unavailable. Export your records regularly and keep the CSV file somewhere safe.

ServiceDue provides interval-based estimates from the information entered by the user. It does not connect to a vehicle's odometer or diagnose mechanical faults. Always follow the vehicle manufacturer's maintenance schedule and consult a qualified service professional when needed.

## Project

Repository: [kkjagdeep-prog/ServiceDue](https://github.com/kkjagdeep-prog/ServiceDue)

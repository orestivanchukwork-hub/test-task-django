# Food Truck Finder

## Overview

This repository contains a Django take-home project for finding nearby food trucks using San Francisco open data.

The solution includes:

- CSV data import into PostgreSQL/PostGIS on startup.
- A read-only API for listing food truck locations.
- A map page that renders the nearest food trucks around a provided point.
- Django admin access for inspecting imported data.

The project is containerized and intended to be started locally with Docker Compose.

<img src="./media/images/food-truck-finder-map.png" alt="Food Truck Finder Map Screenshot" style="width:60%;" />

## Challenge Goal

The goal of the task is to make it possible to find food trucks near a given latitude and longitude.

This implementation addresses that goal with two interfaces:

- A browser-based map view.
- A Django REST Framework endpoint that returns GeoJSON.

Related challenge context is documented in [ASSIGNMENT.md](./ASSIGNMENT.md).

## Implemented Solution

### Data source

- Source file: [django_food_truck/data/food-truck-data.csv](./django_food_truck/data/food-truck-data.csv)
- Import command: [django_food_truck/django_food_truck/finder/management/commands/foodtruck_from_csv.py](./django_food_truck/django_food_truck/finder/management/commands/foodtruck_from_csv.py)

During application startup the container:

1. waits for PostgreSQL,
2. runs migrations,
3. imports the CSV dataset,
4. creates a Django superuser from environment variables.

Startup behavior is defined in [django_food_truck/entrypoint.sh](./django_food_truck/entrypoint.sh).

### Web interface

The map page is rendered with Leaflet and displays markers for food trucks close to the requested point.

- Route: `GET /finder/map/`
- Template: [django_food_truck/django_food_truck/finder/templates/map.html](./django_food_truck/django_food_truck/finder/templates/map.html)

Supported query parameters:

- `point`: longitude and latitude in the format `lng,lat`
- `dist`: search radius
- `limit`: maximum number of returned locations

Example:

```text
http://localhost:8000/finder/map/?dist=300&point=-122.39015723961076,37.72441324329633&limit=5
```

If no matching results are found, the page opens a modal informing the user that the request parameters should be checked.

### API

The API is implemented with Django REST Framework and `rest_framework_gis`.

- Route: `GET /api/v1/food-truck/`
- ViewSet: [django_food_truck/django_food_truck/finder/views.py](./django_food_truck/django_food_truck/finder/views.py)
- Serializer: [django_food_truck/django_food_truck/finder/serializers.py](./django_food_truck/django_food_truck/finder/serializers.py)

The endpoint returns GeoJSON-compatible output based on the `FoodTruck` model and supports the same query shape used by the map flow.

Example:

```text
http://localhost:8000/api/v1/food-truck/?dist=300&point=-122.39015723961076,37.72441324329633&limit=5
```

### Data model

Food truck records are stored in the `FoodTruck` model with a geographic `PointField`, making spatial queries possible through PostGIS.

- Model: [django_food_truck/django_food_truck/finder/models.py](./django_food_truck/django_food_truck/finder/models.py)

Stored fields include applicant name, address, facility type, permit status, schedule URL, dates, and spatial coordinates.

## Tech Stack

- Python
- Django 4.2
- Django REST Framework
- django-rest-framework-gis
- PostGIS / PostgreSQL
- Leaflet
- Docker Compose

Python dependencies are listed in [django_food_truck/requirements.txt](./django_food_truck/requirements.txt).

## Local Setup

### Prerequisites

- Docker
- Docker Compose
- Optional: `make`

### Start with make

```bash
make dev
```

### Start without make

```bash
docker-compose build --no-cache
docker-compose up -d
```

After startup, wait until the initial import completes.

Open:

- App root: `http://localhost:8000/`
- Map view: `http://localhost:8000/finder/map/?dist=300&point=-122.39015723961076,37.72441324329633&limit=5`
- API: `http://localhost:8000/api/v1/food-truck/?dist=300&point=-122.39015723961076,37.72441324329633&limit=5`
- Admin: `http://localhost:8000/admin`

### Default admin credentials

- Username: `superuser`
- Password: `password`
- Email: `admin@example.com`

These values come from [./.env.dev](./.env.dev).

## Project Structure

- [django_food_truck/django_food_truck/finder](./django_food_truck/django_food_truck/finder): food truck domain logic, views, serializer, model, template, import command
- [django_food_truck/django_food_truck/urls.py](./django_food_truck/django_food_truck/urls.py): root routing for admin, finder UI, and API
- [docker-compose.yml](./docker-compose.yml): local application and database services
- [makefile](./makefile): convenience commands for local development

## Notes About Current Behavior

- The root URL redirects to a predefined map query.
- The startup script flushes the database before re-importing data, which is convenient for development but destructive for persisted local state.
- The project uses PostGIS, so a plain SQLite setup is not enough for the spatial features implemented here.
- The current repository contains only placeholder tests in [django_food_truck/django_food_truck/finder/tests.py](./django_food_truck/django_food_truck/finder/tests.py).

## Technical Decisions

- Docker Compose is used to make local execution reproducible.
- PostGIS is used because the challenge is fundamentally geospatial.
- The API is read-only because the task focuses on search and discovery, not record management.
- Leaflet provides a simple browser-side visualization for nearby results.
- CSV import is automated during startup to reduce manual setup steps.

## Limitations

- Automated tests are not implemented yet.
- The startup import always reloads the dataset instead of performing an incremental sync.
- Error handling around CSV parsing and invalid data is minimal.
- The UI is intentionally simple and focused on location display.

## Improvements With More Time

- Add unit and integration tests for import, API filtering, and map behavior.
- Make the import idempotent and avoid full database flushes during startup.
- Add validation and clearer API error responses for invalid query parameters.
- Add API documentation and example responses.
- Improve pagination and filtering controls in the UI.

## Useful Commands

```bash
make dev
docker-compose up -d
docker-compose down -v
chmod +x ./django_food_truck/entrypoint.sh
```

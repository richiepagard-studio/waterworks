# Waterworks

**Waterworks** is a modular Django 5.2 platform for managing water treatment operations. It brings customers, devices, technicians, vendors, installations, and scheduled maintenance into one server-rendered management system.

The project is designed around a reusable app structure, so it can serve as a foundation for water purifier businesses and similar service-management systems.

## Core Modules

- **Accounts:** Phone-number-based authentication, user profiles, dashboards, and role assignment for admins, vendors, technicians, customers, and explorers.
- **Devices:** Device catalog management, including model, stock, guarantee, description, image, and installation count.
- **Installations:** Customer installation records with assigned devices, vendors, technicians, installation codes, and maintenance history.
- **Filter Replacement Management:** Tracks four filter-replacement cycles associated with an installation. Replacement dates are generated at six-month intervals from the installation date, and each cycle has its own completion status.
- **Technicians:** Technician profiles, installer codes, experience, skill levels, and assignment to installations.
- **External Partners:** Vendor records for shops and suppliers, including contact details and account profiles.
- **Dashboard and Home:** Central entry points for browsing the system and viewing key operational information.

### Filter Replacement Workflow

The filter replacement list is used to manage both routine service and repair visits. A technician or administrator can identify an installation, review its scheduled replacement dates, and update each replacement as completed or pending.

It also distinguishes ongoing service relationships from customers who ordered a complete system from the beginning. These customers may need installation and follow-up maintenance workflows that differ from a later one-time repair or filter replacement visit.

> This module is actively under development. Planned improvements will expand its scheduling, reporting, and operational workflows.

## Key Features

- Role-based accounts and profile management
- CRUD workflows for devices, installations, technicians, and vendors
- Installation-specific filter replacement schedules
- Jalali date support for localized date handling
- Django admin management
- PostgreSQL database support
- Docker and Docker Compose deployment
- Gunicorn and Nginx staging configuration
- Server-rendered Bootstrap interface
- Filtering and pagination for operational lists

## Technology Stack

### Backend

![Backend](https://go-skill-icons.vercel.app/api/icons?i=python,bash,django,docker,nginx,postgres)

### Frontend

![Frontend](https://go-skill-icons.vercel.app/api/icons?i=html,css,bootstrap,javascript)

Additional Python packages include Django Filter, django-jalali, django-phonenumber-field, Pillow, Gunicorn, and psycopg2.

## Project Structure

```text
waterworks/
├── apps/
│   ├── accounts/          # Authentication, users, roles, and profiles
│   ├── common/            # Shared models and utilities
│   ├── devices/           # Device catalog and inventory
│   ├── external_partners/ # Vendors and suppliers
│   ├── home/              # Public and dashboard entry pages
│   ├── installations/     # Customer installations and replacement cycles
│   └── technicians/       # Technician profiles and assignments
├── core/
│   ├── settings/          # Environment and database configuration
│   ├── urls.py
│   └── wsgi.py
├── static/
├── templates/
├── Dockerfile
├── docker-compose.yml
├── docker-compose-stage.yml
└── requirements.txt
```

## Requirements

- Python 3.12
- PostgreSQL 14
- Docker and Docker Compose

## Environment Setup

Create a `.env` file inside the `waterworks` directory:

```dotenv
DB_NAME=waterworks
DB_USER=waterworks
DB_PASSWORD=change-me
DB_HOST=postgres
```

Use `DB_HOST=localhost` when PostgreSQL is running directly on the host instead of inside Docker.

## Run with Docker

From the repository root:

```bash
cd waterworks
docker compose up --build
```

The development application will be available at:

```text
http://localhost:8000
```

The development Compose configuration starts PostgreSQL and Django, applies migrations, collects static files, and runs the Django development server.

To run the Nginx staging setup:

```bash
cd waterworks
docker compose -f docker-compose-stage.yml up --build
```

The staging setup exposes Nginx on port `80`.

## Run Locally

```bash
cd waterworks

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt

python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

Make sure PostgreSQL is running and the values in `.env` match its database name, user, password, and host.

## Testing

Run the Django test suite from the `waterworks` directory:

```bash
python manage.py test
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or submitting a pull request.

Before contributing, create a focused branch and keep changes consistent with the existing modular Django structure.

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE) for details.

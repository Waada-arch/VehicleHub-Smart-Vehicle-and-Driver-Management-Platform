# VehicleHub

### A Smart Vehicle & Driver Management Platform

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css3&logoColor=white)

</div>

**VehicleHub** is a Django web application for connecting users with available vehicles and registered drivers. It provides a simple interface for customer inquiries, driver registration, vehicle availability, driver details, and contact messages.

---

## Why VehicleHub?

VehicleHub replaces scattered vehicle and driver information with one organized, easy-to-use web platform.

## Features

- **User Inquiry Form** - Collects visitor details and messages
- **Driver Registration** - Stores driver identity, vehicle, and availability information
- **Vehicle & Driver Directory** - Displays registered drivers and their assigned vehicles
- **Availability Tracking** - Records whether a vehicle or driver is available
- **Contact System** - Allows users to send questions and project feedback
- **Django Admin** - Provides built-in data management
- **Responsive Interface** - Includes reusable HTML, CSS, and image assets

## Tech Stack

| Area | Technology |
|---|---|
| Backend | Python, Django |
| Database | SQLite |
| Frontend | HTML, CSS |
| Development | Django Templates |

## Project Structure

```text
VehicleHub-Smart-Vehicle-and-Driver-Management-Platform/
├── manage.py
├── order/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── v_order/
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   ├── models.py
│   ├── views.py
│   └── urls.py
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.10 or newer
- pip

### Installation

```bash
git clone https://github.com/Waada-arch/VehicleHub-Smart-Vehicle-and-Driver-Management-Platform.git
cd VehicleHub-Smart-Vehicle-and-Driver-Management-Platform
```

Create and activate a virtual environment:

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

Install Django:

```bash
python -m pip install django
```

Apply database migrations:

```bash
python manage.py migrate
```

Start the development server:

```bash
python manage.py runserver
```

Open **http://127.0.0.1:8000/** in your browser.

## Django Admin

Create an administrator account:

```bash
python manage.py createsuperuser
```

Then visit **http://127.0.0.1:8000/admin/**.

## Data Models

- **Login** - User name, email, age, gender, and message
- **Driver** - Personal details, vehicle, license, password, and availability
- **Contact** - Visitor name, email, subject, and message

## Development Notes

- Run migrations whenever model changes are made.
- Use environment variables and a different `SECRET_KEY` before production deployment.
- Securely handle Aadhaar numbers, passwords, and personal information rather than storing or displaying sensitive values in plain text.

## Contributing

Contributions, feature suggestions, and bug reports are welcome. Please open an issue or submit a pull request.

## License

This project is available for educational and development use.

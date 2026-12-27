# Django School Management System

A web app for school administrators to manage students, staff, fees and results. It is built for administrators only: there are no student, parent or teacher portals.

## Features

- **Students:** add, view, edit and delete records, upload photos, and bulk import from CSV
- **Staff:** manage staff profiles and active/inactive status
- **Finance:** create invoices with line items, record receipts, and carry balances forward to the next invoice
- **Results:** create results for several students and subjects at once, then enter test and exam scores
- **Academic setup:** manage sessions, terms, classes and subjects
- **Site settings:** change the school name, slogan and address

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 3.2.5 |
| Database | SQLite |
| Frontend | Django Templates, AdminLTE, django-widget-tweaks |
| Code quality | Black, isort, Flake8 |

## Getting Started

### Prerequisites

- Python 3.9 (the pinned dependencies are old and may not install or run on newer versions)
- Git

### Installation

```bash
git clone https://github.com/Kavi300717/Django-School-Management-System.git
cd Django-School-Management-System

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000

### Default Login

The first migration creates an administrator and sample data (session, terms, classes and subjects).

| Username | Password |
|---|---|
| `admin` | `admin123` |

Change this password immediately:

```bash
python manage.py changepassword admin
```

## Usage

1. Update the school details under **Site Config**.
2. Set up sessions, terms, classes and subjects.
3. Add students and staff.
4. Create invoices and record payments.
5. Create results and enter scores.

### Bulk Student Import

Download the CSV template from the student upload page and fill in these columns:

```
registration_number,surname,firstname,other_names,gender,parent_number,address,current_class
```

- `registration_number` is required. Rows with an existing number are skipped.
- Fill in `current_class` for every row. Missing classes are created automatically.

## Project Structure

```
├── apps/
│   ├── corecode/   # Sessions, terms, classes, subjects, site config
│   ├── students/   # Student records and CSV import
│   ├── staffs/     # Staff records
│   ├── finance/    # Invoices and receipts
│   └── result/     # Scores and results
├── school_app/     # Settings and root URLs
├── templates/      # Shared templates
├── static/         # CSS, JavaScript, plugins
└── manage.py
```

## Development

```bash
python manage.py test
isort.
black 
flake8
```

## Known Limitations

- Staff pages do not require login.
- Grading is incomplete: only totals of 10 or less receive a grade (`A`).
- Saving from the **Current Session/Term** page raises an error.
- Bulk invoice upload is not implemented.

## Deployment

The default settings are for local development only. Before deploying:

- Fix staff page access control
- Move `SECRET_KEY` to an environment variable and generate a new one
- Set `DEBUG = False` and configure `ALLOWED_HOSTS`
- Change the default admin password
- Configure static and media file serving

## Contributing

Pull requests are welcome. For major changes, open an issue first. Please add or update tests.

## License and Credits

Created by Adigun Sherif and released under the MIT License. See `LICENSE.txt`.

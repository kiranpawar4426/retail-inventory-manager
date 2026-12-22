# Retail Inventory and Supplier Manager

A Python command-line app with SQLite to manage products, suppliers, stock movements and low-stock alerts.

> **Status:** In development. The features below are planned.

## Features
- Add, view, update and delete products and suppliers
- Record stock-in and stock-out
- Prevent negative stock
- Search records and view a low-stock report
- Back up data to CSV

## Tech Stack
Python 3, SQLite, Git and GitHub

## Setup
```bash
git clone <https://github.com/kiranpawar4426/retail-inventory-manager.gitl>
cd retail-inventory-manager
python -m venv .venv
```

Activate the environment:

- Windows (PowerShell): `.\.venv\Scripts\Activate.ps1`
- Linux/WSL: `source .venv/bin/activate`

## Run
```bash
python src/main.py
```

## Test
```bash
python -m unittest discover -s tests
```

## Project Structure
| Folder | Contents |
|---|---|
| `src/` | Application code |
| `tests/` | Tests |
| `docs/` | Project documents |
| `scripts/` | Run and backup scripts |
| `data/` | Local data |

## Team
| Role | Name | Responsibility |
|---|---|---|
| Student 1 | [Kiran Pawar] | Foundation and menu |
| Student 2 | [Sandesh Choudhari] | Models and business rules |
| Student 3 | [Nidhi Bhalerao] | Database |
| Student 4 | [Ishwari Rane] | Search and reports |
| Student 5 | [Kalpesh Borase] | Scripts and deployment |
| Student 6 | [Jayesh Pate] | Scripts and deployment |

## Note
This is a student project that uses fictional data only.
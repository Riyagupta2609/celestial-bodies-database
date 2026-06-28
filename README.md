# Celestial Bodies Database

A relational database built using **PostgreSQL** that models a simple universe consisting of galaxies, stars, planets, moons, and asteroids. The project demonstrates database design, table relationships, constraints, and SQL fundamentals.

## Features

- Five relational tables
- Primary Keys and Foreign Keys
- Auto-incrementing IDs using `SERIAL`
- `UNIQUE` and `NOT NULL` constraints
- One-to-Many relationships
- Sample dataset for all tables
- Database dump (`universe.sql`) for easy restoration

## Database Schema

```
Galaxy
   │
   └── Star
         │
         └── Planet
                │
                └── Moon

Asteroid (Independent Table)
```

## Technologies Used

- PostgreSQL
- SQL
- psql

## Project Structure

```
├── universe.sql
└── README.md
```

## Learning Outcomes

- Designed a normalized relational database
- Implemented primary and foreign key relationships
- Applied SQL constraints (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`)
- Created and populated relational tables
- Generated and restored PostgreSQL database dumps

## About

This project was completed as part of the **freeCodeCamp Relational Database Certification**, with additional improvements and documentation added for GitHub.


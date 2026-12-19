# 🎬 Cinema App — Ticket Sales

Cinema ticket-sales application built as a DAM team project at CIFP Elorrieta-Errekamari: a Java desktop application backed by a MySQL database, plus its website and project documentation.

## 🧩 What's inside

- `VentaEntradasCinema/` — Java application (Maven) with MVC structure:
  - DAO layer for clients, purchases, tickets, films and screens (`ClienteDAO`, `CompraDAO`, `EntradaDAO`, `PeliculaDAO`, `SalaDAO`)
  - Invoice generation (`GestorFactura`) with sample ticket invoices
- `BD/` — database design: `cine_elorrieta.sql`, SQL queries and entity-relationship diagram
- `Web_Cinema/` — project website
- `Presentacion/`, `Digitalizacion/`, `Sostinebilidad/` — presentation and project reports

## 🛠️ Tech stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

## ▶️ Run

1. Create the database with `BD/cine_elorrieta.sql` in MySQL.
2. Open `VentaEntradasCinema/` in your IDE and run `AppVentaEntradas`.

## 👩‍💻 Author

[Hajar Nassit](https://github.com/nassithajar) — DAM student, Bilbao

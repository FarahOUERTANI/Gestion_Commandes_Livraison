# 📦 Gestion_Commandes_Livraison

An **Oracle database** for an **order and delivery management system**: customers, products and stock, orders and order lines, deliveries and delivery staff. It includes **analysis views** for stock, sales and delivery tracking.

![Oracle](https://img.shields.io/badge/Oracle-Database-F80000?logo=oracle&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-PL%2FSQL-336791)
![SQL Developer](https://img.shields.io/badge/Tool-SQL%20Developer-F80000)

---

## 📖 Overview

The project models the full life cycle of a customer order:

```
Customer places an order ─▶ order lines (products × quantities) ─▶ stock
          │
          ▼
Delivery assigned to a delivery person ─▶ tracked until delivered / cancelled
          │
          ▼
Cancelled orders are archived in a history table
```

The repository contains a single SQL script (`.sql`), exported from **Oracle SQL Developer** on 17 December 2025. It holds the table definitions, sequences, views, indexes and sample data.

## 🧩 Data Model

### Main tables

| Table | Role | Key columns |
|---|---|---|
| `CLIENTS` | Customers | `NOCLT` (PK), name, address, postal code, city, phone, e-mail |
| `ARTICLES` | Products and stock | `REFART` (PK), designation, purchase price `PRIXA`, sale price `PRIXV`, VAT code, category, stock quantity `QTESTK`, soft-delete flag `SUPP` |
| `COMMANDES` | Orders | `NOCDE` (PK), `NOCLT` → CLIENTS, order date, status `ETATCDE` |
| `LIGCDES` | Order lines | (`NOCDE`, `REFART`) (PK), quantity ordered |
| `LIVRAISONCOM` | Deliveries | (`NOCDE`, `DATELIV`) (PK), delivery person `LIVREUR` → PERSONNEL, payment method, delivery status `ETATLIV` |
| `PERSONNEL` | Staff | `IDPERS` (PK), name, address, city, phone, hire date, login, job code `CODEPOSTE` |
| `POSTES` | Job positions | `CODEPOSTE`, label, index |
| `HCOMMANDESANNULEES` | Cancelled orders history | (`NOCDE`, `DATEANNULATION`) (PK), item count, amount, *cancelled before delivery* flag |

### Relationships

```
CLIENTS 1 ──── * COMMANDES 1 ──── * LIGCDES * ──── 1 ARTICLES
                     │
                     1
                     │
                     * LIVRAISONCOM * ──── 1 PERSONNEL * ──── 1 POSTES
```

### Sequences
| Sequence | Used for |
|---|---|
| `SEQ_CLIENTS` | Customer numbers |
| `SEQ_COMMANDES` | Order numbers |
| `SEQ_PERSONNEL` | Staff IDs |

### Job positions (`POSTES`)
`ADM` Administrator · `DIR` Director · `MAG` Storekeeper · `LIV` Delivery person · `COMP` Accountant · `CFL` Delivery manager

### Status codes
| Code | Delivery status (`ETATLIV`) |
|---|---|
| `EC` | In progress (*En cours*) |
| `LI` | Delivered (*Livrée*) |
| `AL` | Cancelled (*Annulée*) |

Order statuses (`ETATCDE`) used in the sample data: `PR`, `EC`, `LI`, `SO`, `AN`, `AL`.

## 📊 Analysis Views

| View | What it shows |
|---|---|
| `VW_ANALYSE_STOCKS` | Per category: number of products, total stock, stock value at purchase and sale price, average margin, out-of-stock products and low-stock products (≤ 10) |
| `VW_STATS_COMMANDES` | Per month and order status: number of orders, items sold, total amount, average margin |
| `VW_SUIVI_LIVRAISONS` | Delivery tracking: order and delivery dates, customer, city, delivery person, payment method, readable status and **delivery delay in days** |

Example query:
```sql
SELECT * FROM vw_suivi_livraisons
WHERE etat_livraison_libelle = 'En cours'
ORDER BY delai_jours DESC;
```

## 🗃️ Sample Data
The script includes test data: 12 customers, 16 products, 25 orders with 44 order lines, 10 deliveries, 6 staff members and 12 cancelled orders.

> The same schema also contains tables from a separate real-estate exercise (`IMMEUBLE`, `APPARTEMENT`, `PERSONNE`, `CONTRATLOC`, `CONTRATACHAT`, `PROPAPPART`).

## 🚀 Getting Started

### Prerequisites
- An Oracle Database, for example [Oracle Database Free / XE](https://www.oracle.com/database/free/)
- [Oracle SQL Developer](https://www.oracle.com/database/sqldeveloper/) or SQL*Plus

### Load the project
1. Clone the repository:
   ```bash
   git clone https://github.com/FarahOUERTANI/Gestion_Commandes_Livraison.git
   ```
2. Create a dedicated user, for example `commandes`, rather than using `SYSTEM`.
3. The script is a full export of the `SYSTEM` schema, so it also contains Oracle's internal objects (`LOGMNR*`, `AQ$*`, `MVIEW$*`…). Run **only the project's parts**:
   - the sequences `SEQ_CLIENTS`, `SEQ_COMMANDES` and `SEQ_PERSONNEL`,
   - the `CREATE TABLE` statements for the tables listed above,
   - the `CREATE VIEW` statements for the three `VW_*` views,
   - the matching `INSERT` statements and indexes.
4. Replace `"SYSTEM".` with your own schema name, or remove the prefix, before running those statements.

## 🔮 Possible Improvements
- Split the script into clean files: `01_tables.sql`, `02_constraints.sql`, `03_views.sql`, `04_data.sql`
- Add foreign-key and `CHECK` constraints (e.g. allowed status codes)
- Add PL/SQL triggers, e.g. to update stock when an order line is inserted, or to archive cancelled orders automatically
- Store staff passwords as hashes instead of plain text

## 👩‍💻 Author

**Farah Ouertani** – [github.com/FarahOUERTANI](https://github.com/FarahOUERTANI)

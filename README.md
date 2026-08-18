<div align="center">

# ARCA

### Inventory & Point-of-Sale

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square\&logo=android\&logoColor=white)](#)
[![Language](https://img.shields.io/badge/Kotlin-Android-7F52FF?style=flat-square\&logo=kotlin\&logoColor=white)](#)
[![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=flat-square\&logo=jetpackcompose\&logoColor=white)](#)
[![Database](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square\&logo=sqlite\&logoColor=white)](#)
[![Architecture](https://img.shields.io/badge/Architecture-MVVM-0B7285?style=flat-square)](#)
[![Barcode](https://img.shields.io/badge/Scanner-ML%20Kit-4285F4?style=flat-square\&logo=google\&logoColor=white)](#)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)](#license)

**Offline-first inventory and point-of-sale application for Android.**

</div>

---

## About

**ARCA** is an offline-first inventory and point-of-sale application designed for small businesses such as sari-sari stores.

The name ARCA is short for Archive, reflecting the idea of storing, organizing, and keeping important business records such as products, inventory, sales, and receipts in one place.

The mobile version of ARCA focuses on making everyday store operations fast and simple.

Users can manage products, scan barcodes, create sales, update inventory, generate e-receipts, and view sales records without requiring an internet connection.

All data is stored locally on the device using **SQLite through Room**.

> **No server or API is required for ARCA Mobile.**

---

## Core Workflow

```text
Scan Product
     ↓
Validate Barcode
     ↓
Find Product
     ↓
Beep
     ↓
Add to Receipt
     ↓
Update Quantity
     ↓
Update Item Counter
     ↓
Update Total
     ↓
Complete Sale
     ↓
Save Sale + E-Receipt
     ↓
Update Inventory
```

The checkout experience should feel immediate. A successful scan should instantly update the current receipt, quantity, item counter, and total.

---

# Features

### Product Management

* Add products
* Edit products
* Delete products
* Search products
* Organize products by category
* Set cost and selling prices
* Set low-stock thresholds

### Barcode Scanning

* Scan products using the phone camera
* Validate barcodes
* Detect duplicate barcodes
* Find existing products
* Register new products
* Play a success beep after scanning

### Point-of-Sale

* Create a new sale
* Continuously scan products
* Automatically increase quantity for repeated scans
* Real-time item counter
* Real-time receipt
* Real-time total
* Cash input
* Automatic change calculation
* Complete transactions

### Receipts

* Generate receipt numbers
* Save completed sales
* Save e-receipts locally
* View receipt history
* View receipt details
* Reprint receipts
* Share receipts

### Inventory

* Stock In
* Stock Out
* Automatic stock deduction after sales
* Inventory history
* Low-stock detection
* Out-of-stock detection

### Offline Storage

All core ARCA data is stored locally on the device.

```text
Android Phone
      │
      ▼
    ARCA
      │
      ▼
    Room
      │
      ▼
   SQLite
```

---

# Screens

## Dashboard

The main screen showing a quick overview of the store.

Displays:

* Today's sales
* Transaction count
* Total products
* Low-stock products
* Out-of-stock products
* Recent sales
* Quick Scan
* New Sale

---

## New Sale / POS

The main cashier screen.

Users can continuously scan products without leaving the screen.

```text
NEW SALE

Coca-Cola 1.5L
₱75.00 × 2

Lucky Me
₱15.00 × 3

Piattos
₱20.00 × 1

----------------

Items: 6

TOTAL
₱215.00

[ SCAN ]

[ CHARGE ₱215.00 ]
```

---

## Scan Barcode

The camera scanner.

After a successful scan:

```text
Barcode
   ↓
Validate
   ↓
Find Product
   ↓
Add to Receipt
   ↓
Beep
   ↓
Update Counter
   ↓
Update Total
```

If the barcode is not registered, the user can register it as a new product.

---

## Product Details

Displays:

* Product name
* Barcode
* Category
* Cost price
* Selling price
* Current stock
* Low-stock threshold
* Sales history
* Inventory history

Actions:

* Add Stock
* Stock Out
* Edit
* Delete

---

## Products

Product management screen.

Features:

* Search
* Filter
* Sort
* Add Product
* Scan Barcode
* View Product Details

---

## Inventory

Displays current stock.

Filters:

* All
* In Stock
* Low Stock
* Out of Stock

Completed sales automatically deduct the appropriate quantity from inventory.

---

## Inventory History

Shows stock movements.

Transaction types:

* Stock In
* Stock Out
* Sale
* Adjustment

---

## Sales History

Displays completed transactions.

```text
Today's Sales

Receipt #00125
₱215.00
10:32 AM

Receipt #00124
₱350.00
10:14 AM

Receipt #00123
₱720.00
09:48 AM
```

---

## E-Receipt

A completed sale generates an e-receipt stored locally.

```text
ARCA
Official Receipt

Receipt #00125
August 19, 2026

Coca-Cola 1.5L
2 × ₱75.00       ₱150.00

Lucky Me
3 × ₱15.00        ₱45.00

Piattos
1 × ₱20.00        ₱20.00

-------------------------
TOTAL             ₱215.00

Cash              ₱500.00
Change            ₱285.00

Thank you!
```

---

## Categories

Users can:

* Add categories
* Edit categories
* Delete categories
* View products by category

---

## Settings

### Appearance

```text
Theme

○ Light
○ Dark
○ System Default
```

Light Mode is the default.

### Other Settings

* Store information
* Currency
* Low-stock defaults
* Receipt settings
* Scan sound
* Database information
* Backup
* Restore
* Clear local data
* About ARCA

---

# Real-Time POS

The active receipt should update immediately after every successful scan.

```text
Barcode Scan
     ↓
Product Found
     ↓
┌──────────────────────┐
│ Product              │
│ Quantity              │
│ Price                 │
│ Subtotal              │
└──────────┬───────────┘
           ↓
     Current Receipt
           ↓
   ┌───────┼────────┐
   ↓       ↓        ↓
 Items    Total   Products
Counter            Quantity
```

No manual refresh should be required.

### Scan Feedback

Successful scan:

* Short beep
* Product added
* Quantity updated
* Item counter updated
* Total recalculated

Failed scan:

* Error feedback
* Barcode information shown
* Option to register the product

---

# Checkout

After scanning all products:

```text
TOTAL
₱215.00

Cash
₱500.00

Change
₱285.00

[ COMPLETE SALE ]
```

Completing a sale should:

1. Create the sale record.
2. Create the sale items.
3. Deduct inventory.
4. Create inventory transactions.
5. Save the e-receipt.
6. Clear the active receipt.
7. Display the completed receipt.

These operations should be handled as a single database transaction.

---

# Database

ARCA uses **Room over SQLite** for local data storage.

## Products

```text
products
--------
id
barcode
name
category_id
cost_price
selling_price
stock_quantity
low_stock_threshold
created_at
updated_at
```

## Categories

```text
categories
----------
id
name
created_at
updated_at
```

## Sales

```text
sales
-----
id
receipt_number
subtotal
total
cash_received
change_amount
created_at
```

## Sale Items

```text
sale_items
----------
id
sale_id
product_id
product_name
quantity
unit_price
subtotal
```

Product name and price are stored with the sale item so historical receipts remain accurate even if the product information changes later.

## Inventory Transactions

```text
inventory_transactions
----------------------
id
product_id
type
quantity
previous_stock
new_stock
reference_id
note
created_at
```

---

# Architecture

```text
┌──────────────────────────┐
│       Jetpack UI         │
│      Jetpack Compose     │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│        ViewModel         │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│       Repository         │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│           Room           │
└────────────┬─────────────┘
             ↓
┌──────────────────────────┐
│          SQLite          │
└──────────────────────────┘
```

---

# Brand Identity

ARCA keeps its original **blue and dark-blue brand identity**.

### Brand Personality

**Reliable · Clean · Practical · Organized · Modern**

The interface should use:

* Dark blue
* Blue accents
* White/light surfaces
* Clear typography
* Simple icons
* Solid colors
* Consistent spacing

Avoid excessive gradients and decorative elements.

The design should prioritize the store workflow over unnecessary decoration.

---

# Theme

ARCA supports:

* **Light Mode**
* **Dark Mode**
* **System Default**

Light Mode is the default.

The theme changes the appearance, not the brand.

Both modes should retain the same ARCA blue identity.

---

# Technology Stack

<div align="center">

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square\&logo=kotlin\&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square\&logo=jetpackcompose\&logoColor=white)
![Room](https://img.shields.io/badge/Room-003B57?style=flat-square)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square\&logo=sqlite\&logoColor=white)
![ML Kit](https://img.shields.io/badge/Google%20ML%20Kit-4285F4?style=flat-square\&logo=google\&logoColor=white)



| Technology      | Purpose                  |
| --------------- | ------------------------ |
| Kotlin          | Android development      |
| Jetpack Compose | User interface           |
| Room            | Local database layer     |
| SQLite          | Local data storage       |
| Google ML Kit   | Barcode scanning         |
| MVVM            | Application architecture |

 </div>
---

# V1 — Initial Release

### Foundation

* [ ] Android project setup
* [ ] ARCA theme
* [ ] Light/Dark/System theme
* [ ] Room database
* [ ] Database entities
* [ ] Repository
* [ ] ViewModels

### Products

* [ ] Product CRUD
* [ ] Product search
* [ ] Product details
* [ ] Categories
* [ ] Barcode registration

### Barcode

* [ ] Camera scanner
* [ ] Barcode validation
* [ ] Duplicate detection
* [ ] Product lookup
* [ ] Scan success beep
* [ ] Scan error feedback

### POS

* [ ] New Sale screen
* [ ] Real-time receipt
* [ ] Real-time item counter
* [ ] Real-time total
* [ ] Repeated-scan quantity increment
* [ ] Stock availability checking
* [ ] Cash input
* [ ] Automatic change calculation
* [ ] Complete Sale

### Receipts

* [ ] Receipt number generation
* [ ] Save sales
* [ ] Save sale items
* [ ] Save e-receipts
* [ ] Sales history
* [ ] Receipt details
* [ ] Share receipt
* [ ] Reprint support

### Inventory

* [ ] Stock In
* [ ] Stock Out
* [ ] Automatic stock deduction
* [ ] Inventory history
* [ ] Low-stock detection
* [ ] Out-of-stock detection

### Settings

* [ ] Theme
* [ ] Scan sound
* [ ] Store information
* [ ] Receipt settings
* [ ] Backup
* [ ] Restore
* [ ] Clear local data

---

# Offline-First

ARCA Mobile does not require an internet connection for its core functionality.

```text
                 ARCA
                  │
       ┌──────────┴──────────┐
       │                     │
    Camera                Local DB
       │                     │
    Barcode              Room/SQLite
       │                     │
       └──────────┬──────────┘
                  │
       Products + Sales
       + Receipts + Stock
```

There is intentionally **no server or API in V1**.

The phone is the database.

---

# License

This project is licensed under the Apache License 2.0.

Copyright © 2026 Jhon Renier Tambogon

You are allowed to use, modify, and distribute this project under the terms of the Apache License 2.0. Any distributed copies or substantial portions of this project must include the original copyright notice and license.

For more information, see the full license: https://www.apache.org/licenses/LICENSE-2.0

---

# Contributors

<div align="center">

### ARCA Mobile

Developed and maintained by the **ARCA Project Contributors and Co-Founders**.

</div>

| Contributor                  | Role                                              |
| -----------------------------| ------------------------------------------------- |
| **Renier Jhon Tambogon**     | Founder · Lead Developer · Project Manager        |
| **[Contributor Name]**       | Co-Founder · UI/UX                                |
| **[Contributor Name]**       | Co-Founder · developer                            |
| **[Contributor Name]**       | Co-Founder · Tester                               |
| **[Contributor Name]**       | Co-Founder · [Role]                               |
| **[Contributor Name]**       | Contributor · [Role]                              |

<div align="center">

**ARCA — Inventory & Point-of-Sale**

</div>


---

<div align="center">

### ARCA

**Scan. Sell. Track.**

**Everything stays local.**

</div>

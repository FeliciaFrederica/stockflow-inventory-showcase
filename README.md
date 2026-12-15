# StockFlow

A web-based inventory and sales management application designed to help businesses manage products, monitor stock, and handle transactions efficiently.

## Project Overview

StockFlow is a web-based inventory and sales management application designed to help businesses manage their products, monitor stock levels, and record sales transactions in one centralized platform.

The application supports multiple stores within a shared system, with role-based access control to ensure that each user can only access data and features according to their assigned role.

StockFlow is designed to support different business workflows through flexible product pricing, inventory management, and transaction handling.

## User Roles

### Platform Admin
Responsible for managing stores across the platform, including store registration, activation status, pricing mode configuration, and store management.

### Store Admin
Responsible for managing store operations, including products, categories, brands, cashiers, inventory, transactions, and store settings.

### Cashier
Responsible for handling daily sales transactions and accessing operational features assigned to the cashier role.


## Key Features

### Inventory Management
- Product management with create, edit, and detail views.
- Category and brand management.
- Stock monitoring with active, low-stock, and out-of-stock indicators.
- Product condition management for new and used products.

### Flexible Pricing
- Fixed pricing mode with predefined product prices.
- Flexible pricing mode with manually entered prices during transactions.
- Store-level pricing configuration.

### Sales & Transactions
- Sales transaction management.
- Multiple payment methods.
- Paid and unpaid transaction status.
- Transaction details and receipt generation.
- Automatic stock deduction after successful transactions.

### Store Management
- Multi-store management by Platform Admin.
- Store activation and deactivation.
- Permanent store deletion.
- Cashier account management by Admin Toko.

### Notifications & Settings
- Stock-related notifications.
- Transaction notifications.
- Store preferences and display settings.
- Receipt customization.
- Application release notes.

## Tech Stack

### Frontend
- Next.js
- React
- TypeScript
- CSS Modules

### Backend
- Next.js API Routes
- Prisma ORM
- Neon PostgreSQL

### Authentication & Infrastructure
- Neon Auth
- Vercel
- Git & GitHub

## Technical Highlights

- **Multi-Tenant Architecture** — Multiple stores operate within a shared database while maintaining separate data environments.
- **Role-Based Access Control (RBAC)** — Access permissions are managed based on user roles: Platform Admin, Admin Toko, and Kasir.
- **Store Data Isolation** — Store-specific data is restricted to its respective store to prevent unauthorized cross-store access.
- **Database Transactions** — Critical sales operations use database transactions to maintain data consistency.
- **Inventory Synchronization** — Product stock is automatically updated when sales transactions are completed.
- **Flexible Business Configuration** — Each store can configure its own pricing mode and operational preferences.

### General

#### Login
![Login](screenshots/general/login.png)

#### Notifications
![Notifications](screenshots/general/notifications.png)

#### Profile
![Profile](screenshots/general/profile.png)

#### Settings
![Settings](screenshots/general/settings.png)

#### Release Notes
![Release Notes](screenshots/general/release-notes.png)

### Platform Admin

#### Dashboard
![Platform Admin Dashboard](screenshots/platform-admin/dashboard.png)

#### Store Management
![Store Management](screenshots/platform-admin/stores.png)

### Admin Toko

#### Dashboard
![Admin Dashboard](screenshots/admin-toko/dashboard.png)

#### Product Management
![Product Management](screenshots/admin-toko/products.png)

#### Cashier Management
![Cashier Management](screenshots/admin-toko/cashier-management.png)

#### Transactions
![Transactions](screenshots/admin-toko/transactions.png)

### Kasir

#### Dashboard
![Cashier Dashboard](screenshots/kasir/dashboard.png)

## Project Status

StockFlow is an actively developed personal portfolio project.

The application has been implemented with core inventory management, sales transactions, multi-store management, and role-based access control features.

## Author

Developed by **Felicia Frederica**.

This project was built as part of a personal software development portfolio.


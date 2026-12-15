# Supermarket Management System

A multi-branch desktop supermarket management system designed to centralize accounts, products, branch stock, sales transactions, and reporting into a single system.

## Key Features & Roles
- **Role-Based Access Control (RBAC):** Supports **Global Admin**, **Local Admin (Manager)**, and **Cashier** roles with dedicated permissions.
- **Product & Stock Management:** Add, edit, and delete products; track stock levels across branches.
- **POS Sales & Payments:** Process customer purchases, record sales transactions, and handle payments.
- **System Settings & Reporting:** Configure tax rates and currency settings, and generate sales, stock, and management reports.

## System Architecture & Database
- **Architecture:** User → Login → Role-Based Dashboard → System Functions → JDBC → MySQL
- **Core Entities:** `users`, `branches`, `products`, `sales`, `sale_products`, `payments`, `system_settings`

## Technologies Used
- **Programming Language:** Java (JDK 8 or higher)
- **Desktop UI / Frontend:** Java Swing Framework
- **Database:** MySQL Database
- **Database Connectivity:** JDBC (Java Database Connectivity), MySQL Connector/J Driver
- **Security & Access Control:** Role-Based Access Control (RBAC) via `UserSession`

## Testing & Quality Assurance
- **Unit Testing:** Insert, update, and delete operations
- **Integration Testing:** Sales → Payment → Stock Update workflow
- **System Testing:** End-to-end workflows across all user roles
- **Database Testing:** Relationships, constraints, and stock calculations
- **Security & User Acceptance Testing:** Role restrictions and supermarket operational readiness

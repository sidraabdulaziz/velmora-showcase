
# Velmora

### Custom eCommerce Platform

A database-driven eCommerce application combining a customer storefront, a comprehensive administration system, and an integrated web installer.

![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?style=flat-square&logo=php&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.4+-003545?style=flat-square&logo=mariadb&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-Templates-F05340?style=flat-square)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

---

## Project Overview

Velmora is a custom eCommerce application designed to manage online retail operations through a unified platform.

The project combines storefront functionality, backend business logic, database architecture, administrative workflows, and a dedicated installation system.

**Project focus:** Backend development, database engineering, application architecture, and eCommerce operations.

## Application Capabilities

| Storefront | Administration |
| :--- | :--- |
| Product catalog & collections | Product & variant management |
| Search & navigation | Inventory management |
| Shopping cart & checkout | Order management |
| Customer accounts | Customer management |
| Wishlist & product reviews | Analytics & reporting |
| Order history | Content management |

## Engineering Highlights

### 01. Custom Application Architecture

A customized Laravel directory structure that separates public web entry points from the core application.

### 02. Database Engineering

Relational database architecture supporting products, variants, orders, customers, inventory, and store operations.

### 03. Backend Development

Application controllers, models, business logic, administrative workflows, and database-driven functionality.

### 04. Application Security

Authentication, administrator access control, authenticator-based MFA, and request rate limiting.

### 05. Integrated Web Installer

A dedicated installation wizard designed to configure the database and create the initial administrator account.

### 06. Demo Data Management

Optional sample data installation for demonstrating storefront functionality and administrative workflows.

## System Architecture

```text
Velmora
│
├── index.php           Application entry
├── install.php         Web installer
├── .htaccess           Routing & protection
│
└── core/
    ├── app/            Business logic
    ├── bootstrap/      Application bootstrap
    ├── config/         Configuration
    ├── database/       Schema & demo data
    ├── public/         Frontend assets
    ├── resources/      Views & templates
    ├── routes/         Application routes
    └── storage/        Application storage
```

## Technology Stack

| Layer | Technology |
| :--- | :--- |
| Backend | PHP 8.4.1+, Laravel 13 |
| Database | MariaDB 10.4.32+, MySQL-compatible database layer |
| Template Engine | Laravel Blade |
| Frontend | HTML, CSS, JavaScript |
| Styling | Tailwind CSS 4 |
| Build Tools | Vite, Composer |
| Deployment | Apache / LiteSpeed |

## Project Gallery

Actual application screenshots will be added to demonstrate the storefront, administration panel, inventory management, order workflows, and installation wizard.

## Development Scope

- Backend architecture and development
- Database design and management
- eCommerce business logic
- Storefront and administration interfaces
- Authentication and access control
- Installation and deployment workflows

## Project Status

The application source contains the documented modules. Full runtime verification and security auditing are pending.

## Source Availability

Velmora is a proprietary software project.

This repository serves as a public engineering showcase. The complete application source code is maintained in a private repository.

---

## Developer

**Sidra DevLab**

Backend Developer — PHP, Laravel & MySQL

[GitHub](https://github.com/SidraDevLab) · [Fiverr](https://www.fiverr.com/s/jyo2807) · [LinkedIn](https://www.linkedin.com/in/sidra-abdul-aziz/)

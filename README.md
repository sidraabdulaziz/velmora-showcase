<p align="center">
  <img width="100%" src="media/velmora-header.png" alt="Velmora — eCommerce Engineering Showcase" />
</p>

<h2 align="center">The systems behind a complete online store.</h2>
<p align="center">A custom Laravel eCommerce application connecting a customer storefront,<br />store administration, relational data and a dedicated web installer.</p>
<p align="center"><strong>Designed &amp; developed by Sidra DevLab</strong></p>

## Technology stack

<div align="center">
<table>
<tr>
<td align="center" width="140"><img src="media/php.png" width="64" height="64" alt="PHP" /><br /><strong>PHP</strong><br /><sub>8.4.1+ installer</sub></td>
<td align="center" width="140"><img src="media/laravel.png" width="64" height="64" alt="Laravel 13" /><br /><strong>Laravel 13</strong><br /><sub>Application framework</sub></td>
<td align="center" width="140"><img src="media/mysql.png" width="64" height="64" alt="MySQL / MariaDB" /><br /><strong>MySQL / MariaDB</strong><br /><sub>Relational data</sub></td>
<td align="center" width="140"><img src="media/blade.png" width="64" height="64" alt="Blade" /><br /><strong>Blade</strong><br /><sub>Tailwind CSS &amp; Vite</sub></td>
</tr>
</table>
</div>

## Project gallery

<p align="center">Select any image or title to view the complete page.</p>

<div align="center">
<table>
<tr>
<td align="center" valign="top" width="33%"><a href="screenshots/01-storefront-home.png"><img src="thumbnails/01-storefront-home.jpg" width="250" alt="Homepage" /><br /><strong>Homepage</strong></a></td>
<td align="center" valign="top" width="33%"><a href="screenshots/02-storefront-shop.png"><img src="thumbnails/02-storefront-shop.jpg" width="250" alt="Shop &amp; collections" /><br /><strong>Shop &amp; collections</strong></a></td>
<td align="center" valign="top" width="33%"><a href="screenshots/07-product-details.png"><img src="thumbnails/07-product-details.jpg" width="250" alt="Product details" /><br /><strong>Product details</strong></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="screenshots/08-shopping-cart.png"><img src="thumbnails/08-shopping-cart.jpg" width="250" alt="Shopping cart" /><br /><strong>Shopping cart</strong></a></td>
<td align="center" valign="top" width="33%"><a href="screenshots/09-checkout.png"><img src="thumbnails/09-checkout.jpg" width="250" alt="Checkout" /><br /><strong>Checkout</strong></a></td>
<td align="center" valign="top" width="33%"><a href="screenshots/03-admin-dashboard.png"><img src="thumbnails/03-admin-dashboard.jpg" width="250" alt="Admin dashboard" /><br /><strong>Admin dashboard</strong></a></td>
</tr>
<tr>
<td align="center" valign="top" width="33%"><a href="screenshots/04-admin-products.png"><img src="thumbnails/04-admin-products.jpg" width="250" alt="Product management" /><br /><strong>Product management</strong></a></td>
<td align="center" valign="top" width="33%"><a href="screenshots/05-admin-inventory.png"><img src="thumbnails/05-admin-inventory.jpg" width="250" alt="Inventory management" /><br /><strong>Inventory management</strong></a></td>
<td align="center" valign="top" width="33%"><a href="screenshots/06-admin-orders.png"><img src="thumbnails/06-admin-orders.jpg" width="250" alt="Order management" /><br /><strong>Order management</strong></a></td>
</tr>
</table>
</div>

<p align="center"><sub>Offline-rendered previews based on original application templates, assets and demonstration data. These are not captures of a running installation.</sub></p>

## From storefront to store operations

Velmora brings online shopping, store administration and installation into one database-driven application. The project focuses on practical commerce workflows and backend engineering.

### Customer storefront

**Product catalog · Search & collections · Shopping cart · Checkout**  
Product details, customer accounts, order history, wishlists and product reviews are represented in the application source.

### Store administration

**Products & variants · Inventory · Orders · Customers**  
The administration system includes store management, invoices, fulfillment, analytics, content, menus and homepage sections.

### Backend engineering

**Business logic · Relational database · Authentication & access control**  
Laravel controllers, models and database schemas support the store's operations. The source includes administrator middleware, authenticator-based MFA and rate limiting.

### Installation and deployment

**Web installer · Database initialization · Demo data**  
A dedicated installation wizard prepares an empty database and creates the initial administrator. Optional demonstration data supports sample stores.

## Application architecture

> Public web entry points are separated from the Laravel application under `core/`.

<p align="center"><strong>Storefront &amp; Admin &nbsp; → &nbsp; Laravel Core &nbsp; → &nbsp; MariaDB</strong></p>

```text
velmora/
├── index.php        Application entry point
├── install.php      Web installation wizard
├── .htaccess        Routing and access rules
└── core/
    ├── app/         Controllers, models and business logic
    ├── database/    Schema, migrations and demo data
    ├── resources/   Blade views and frontend source
    ├── routes/      Application routes
    └── public/      Compiled frontend assets
```

## Technical details

| Layer | Technology |
| :--- | :--- |
| Backend | PHP 8.4.1+ installer, Laravel 13 |
| Database | MariaDB 10.4.32+, MySQL-compatible layer |
| Frontend | Blade, HTML, CSS, JavaScript, Tailwind CSS 4 |
| Tooling | Composer, Vite |
| Deployment | Apache / LiteSpeed |

## Project status

This repository is a public engineering showcase. The complete proprietary application source remains private. The described modules are present in the source; full runtime verification and security auditing are pending. No open-source license is granted here.

---

<h2 align="center">Let's work together</h2>
<p align="center">Need a custom backend, eCommerce application or help with an existing system?<br />Get in touch with <a href="https://github.com/SidraDevLab"><strong>Sidra DevLab</strong></a>.</p>

<div align="center">
<table>
<tr>
<td align="center" width="210"><a href="https://www.fiverr.com/s/jyo2807"><img src="media/fiverr.png" width="42" height="42" alt="Fiverr" /><br /><strong>Hire me on Fiverr</strong></a><br /><sub>Freelance services</sub></td>
<td align="center" width="210"><a href="https://www.linkedin.com/in/sidra-abdul-aziz/"><img src="media/linkedin.png" width="42" height="42" alt="LinkedIn" /><br /><strong>Connect on LinkedIn</strong></a><br /><sub>Professional networking</sub></td>
</tr>
</table>
</div>

<p align="center"><strong>Learn. Build. Debug. Innovate.</strong></p>

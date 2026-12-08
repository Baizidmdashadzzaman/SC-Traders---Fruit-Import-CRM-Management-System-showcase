# SC Traders - Fruit Import CRM & Management System

A comprehensive Customer Relationship Management (CRM) and management system built for **SC Traders**, a fruit import business. The system manages the complete supply chain flow from customer requirements to final market sales, built with **Laravel 8**, **Laravel Sanctum** (API authentication), and **Vue.js**.

---

## 📋 Business Workflow

The system follows the fruit import supply chain:

1. **Customer** tells their fruit requirements to an **Agent**
2. **Agent** forwards the requirement to the **Owner**
3. **Owner** sends the requirement to the **Supplier**
4. **Supplier** ships the fruits by **air**
5. **Owner** receives the shipment and distributes to **Agents**
6. **Agent** delivers to **Customers**
7. **Customer** sells to the **general public**

### System Entities

| Entity | Role in Flow |
|--------|-------------|
| **Owner** | Admin user who manages the entire operation |
| **Agent** | Collects customer requirements, distributes fruits to customers |
| **Customer** | Places fruit requirements through agents, sells to public |
| **Supplier** | Supplies fruits, ships via air cargo |
| **Shipment** | Tracks each air freight shipment with costs, weights, and financials |
| **Purchase** | Records purchases from suppliers |
| **Sale** | Records sales to customers/agents |

---


## 🖼️ Screenshots

![Home Dashboard](image.png)


### 📋 How to Add Screenshots

1. Run the application: `php artisan serve`
2. Visit http://127.0.0.1:8000/ and http://127.0.0.1:8000/admin/login
3. Take screenshots of each page
4. Save them as PNG/JPG in `public/screenshots/`
5. Update the image paths in this README

---

## ▶️ Demo Video

Watch a walkthrough of the SC Traders Fruit Import CRM system:

[![SC Traders CRM Demo](https://img.youtube.com/vi/eEI3pkECX9s/0.jpg)](https://www.youtube.com/watch?v=eEI3pkECX9s)

**Video:** https://www.youtube.com/watch?v=eEI3pkECX9s

---

## 🚀 Features

- **Agent Management** – Register and manage agents who act as intermediaries
- **Customer Management** – Track customers linked to specific agents
- **Supplier Management** – Manage fruit suppliers and their details
- **Shipment Management** – Complete shipment lifecycle tracking (issued, submitted, received, distributed)
  - Air freight cost tracking
  - Weight management (net weight, stock weight)
  - Cost calculations in multiple currencies (Baht, Taka)
  - Profit/Loss reporting per shipment
- **Purchase Management** – Record purchases from suppliers
- **Sale Management** – Record sales to customers with profit tracking
- **Product Management** – Manage fruit products with pricing and stock
- **Reports** – Shipment reports, profit/loss statements, market dues
- **Authentication** – Laravel Sanctum-based API authentication with admin panel
- **Responsive UI** – Built with Bootstrap 4, AdminLTE, and Vue.js

---

## 🛠️ Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend | Laravel 8.x (PHP) |
| Authentication | Laravel Sanctum |
| Frontend | Vue.js 2.x, Bootstrap 4 |
| Build Tool | Laravel Mix |
| Database | MySQL / SQLite / PostgreSQL |
| PDF Generation | barryvdh/laravel-dompdf |
| PWA | silviolleite/laravelpwa |

---

## 📦 Installation

### Prerequisites

- PHP ^7.3 or ^8.0
- Composer
- Node.js & NPM
- MySQL (or other supported database)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Baizidmdashadzzaman/SC-Traders-crm-and-management-system-laravel-vuejs.git
cd SC-Traders-crm-and-management-system-laravel-vuejs
```

### Step 2: Install PHP Dependencies

```bash
composer install
```

### Step 3: Environment Setup

```bash
cp .env.example .env
```

Edit `.env` and configure your database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password
```

Generate the application key:

```bash
php artisan key:generate
```

### Step 4: Install NPM Dependencies

```bash
npm install
```

### Step 5: Run Migrations and Seeders

```bash
php artisan migrate
# Optional: run seeders if available
php artisan db:seed
```

### Step 6: Build Frontend Assets

For development:

```bash
npm run dev
```

For production:

```bash
npm run prod
```

### Step 7: Start the Application

```bash
php artisan serve
```

The application will be available at **http://127.0.0.1:8000/**

---

## 📁 Project Structure

```
SC-Traders-crm-and-management-system-laravel-vuejs/
├── app/
│   ├── Http/Controllers/          # Controllers (Auth, Agent, Customer, Supplier, Shipment, Sale, Purchase, etc.)
│   ├── Models/                    # Eloquent models (Agent, Customer, Supplier, Shipment, Sale, Purchase, etc.)
│   └── ...
├── database/
│   ├── factories/                 # Model factories
│   ├── migrations/                # Database migrations
│   └── seeders/                   # Database seeders
├── public/
│   ├── resource/docs/             # Documentation assets (AdminLTE CSS)
│   └── ...
├── resources/
│   ├── views/                     # Blade views (auth, layouts, home, welcome)
│   └── js/                        # Vue.js frontend code
├── routes/
│   ├── api.php                    # API routes
│   └── web.php                    # Web routes (including SPA catch-all route)
├── sql/                           # SQL dump files
├── composer.json                  # PHP dependencies
├── package.json                   # NPM dependencies
├── webpack.mix.js                 # Laravel Mix configuration
└── README.md                      # This file
```

---

## 🔑 Default Admin Access

After installation, access the admin CRM panel:

- **URL:** http://127.0.0.1:8000/admin/login
- **Username:** `admin`
- **Password:** `public`

---

## 📊 Key Modules

### Shipment Module
The core of the fruit import business. Each shipment tracks:
- Shipment number and dates (issued, submitted, received, distributed)
- Supplier association
- Financial details (freight cost, exchange rate, C&F cost, transport, bank charges, overhead)
- Weight tracking (net weight, stock weight)
- Profit/Loss calculation per product
- Shipment status workflow

### Agent Module
- Agent registration with code, contact info, company, division
- Wallet balance tracking
- Agent status management

### Customer Module
- Customer registration linked to an agent
- Contact information and address
- Customer status tracking

### Supplier Module
- Supplier details (code, phone, address, company, division)
- Supplier status management

### Sales & Purchase
- Complete purchase and sales recording
- Payment tracking (paid vs remaining amounts)
- Discount management
- Admin approval workflow

---

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

---

## 🤝 Support

For issues or feature requests, please open an issue on the GitHub repository:

https://github.com/Baizidmdashadzzaman/SC-Traders-crm-and-management-system-laravel-vuejs


# PharmaLogix Pro — Full-Stack Pharmaceutical ERP System

PharmaLogix Pro is an enterprise-grade, mobile-responsive Management Information System (MIS) and Enterprise Resource Planning (ERP) platform built specifically for retail pharmacies and pharmaceutical distributors. 

The system bridges the gap between generic inventory trackers and high-fidelity pharmaceutical workflows by accurately managing complex unit-level arithmetic (Packs vs. Loose Items), automating financial ledgers, and providing real-time data analytics.

---

## 🚀 Key Features & Business Logic

### 1. Dynamic Stock & Unit Synchronization
Unlike standard inventory systems that track stock as a single integer, PharmaLogix Pro uses a specialized dynamic pool formula:
$$\text{Total Available Units} = (\text{Packs} \times \text{Quantity Per Pack}) + \text{Loose Units}$$
When a sale is completed, the system automatically subtracts from the total pool, calculates the floor value for remaining full packs, and assigns the remainder to loose quantities, preventing stock discrepancies.

### 2. Live Analytics Dashboard
* **Sales Monitoring:** Real-time calculation of total revenue, individual sales count, and cumulative batch valuations.
* **Proactive Alerts:** Instant visibility into critical operational bottlenecks such as low-stock thresholds and upcoming item expiries.

### 3. Automated Financial Ledger
* Generates an immutable, reverse-chronological transaction history tracking sub-totals, customizable discount matrices, final settlement values, customer names, and cashier tracking identifiers (`soldBy`).

### 4. Supply Chain "Upsert" Automation
* Registers incoming bulk batches smoothly. If a batch belongs to a medicine profile that does not yet exist in the core registry, the backend automatically "upserts" and instantiates a new parent medicine profile on the fly.

### 5. Role-Based Access Control (RBAC) & Enterprise Security
* Secured with JWT-based stateful authentication. Protected routes and operations ensure that sensitive accounting layers, administrative configurations, and logging entries are strictly gated by defined roles (`Admin` vs. `Staff`).

---

## 🛠 Tech Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React.js, TypeScript, Tailwind CSS, Framer Motion, Lucide React |
| **Backend** | Node.js, Express.js, TypeScript |
| **Database** | MongoDB, Mongoose ODM |
| **Authentication** | JSON Web Tokens (JWT), Bcrypt.js |
| **Deployment** | Railway App Cloud Infrastructure |

---

## ⚙️ Environment Variables

To run this project locally or in production, configure the following environment variables in a `.env` file within your backend directory:

```env
PORT=5000
MONGO_URL=mongodb://<username>:<password>@<host>:<port>/<database>
JWT_SECRET=your_super_secure_long_random_secret_string
NODE_ENV=production
```

# Insallation Setup
Prerequisites
Node.js (v18+ recommended)

MongoDB instance (Local or via Cloud Provider like Railway)

1. Clone the Repository

git clone [https://github.com/laurelsoftwarecompany/Pharma-Logix.git](https://github.com/laurelsoftwarecompany/Pharma-Logix-pro.git)
cd pharmalogix-pro

2. Backend Setup

cd backend
npm install

# To build and run TypeScript in production compilation

npm run build
npm start

3. Frontend Setup

cd ../frontend
npm install
npm run build

# To preview the production bundle locally

npm run preview

🧪 API Architecture Overview

Authentication Endpoints

POST /api/auth/register - Registers a new system operator (Gated Admin restriction).

POST /api/auth/login - Authenticates user credentials and returns a secure sign-on token.

Batch & Inventory Endpoints

POST /api/batches - Secure endpoint to register incoming drug batches and sync core storage metrics.

GET /api/batches - Fetches active drug batches categorized by batch sequences.

Sales & Ledger Endpoints

POST /api/sales/process - Executes transactions, processes unit pool calculations, updates stock levels, and appends a ledger log.

GET /api/sales/ledger - Fetches the full financial auditing spreadsheet.

GET /api/sales/analytics - Computes total organizational metrics, valuation models, and supplier performance index indicators.

🛡 System Architecture & Resilience

Strict Type Definitions: Written comprehensively in TypeScript to guarantee build-time safety and eliminate type-casting side-effects on critical financial calculations.

Fail-Safe Historical Logging: The ledger processing architecture runs on isolated try/catch sub-blocks, ensuring that a history log operational warning never interrupts or rolls back an active customer checkout execution.

Developed for internal deployment and performance scalability. Unauthorized redistribution or system modification is strictly governed by company compliance frameworks.

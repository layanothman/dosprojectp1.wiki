# Bazar Bookstore Wiki

Welcome to the project wiki for **Bazar Bookstore**, developed by **Layan Othman** and **Nagham Hanini** as part of the Distributed and Operating Systems course.

---

##  Project Overview
**Bazar Bookstore** is a microservice-based distributed online bookstore system. It simulates a simplified e-commerce platform and demonstrates the core principles of distributed systems, RESTful communication, and containerized deployment using Docker.

---

##  Architecture

###  Microservices Used
- **Catalog Service**
  - Stores and manages book records.
  - Provides endpoints to search by topic, get book info, and process purchase requests.

- **Order Service**
  - Validates purchases from the client.
  - Forwards the order to the catalog service.

- **Client Service (CLI)**
  - Allows the user to interact with the system using commands:
    - `search-book-title`
    - `info-book-item-number`
    - `purchase-book-by-item-number`

---

##  Technologies Used
- Node.js
- Commander & Inquirer (for CLI)
- Axios (for service communication)
- SQLite (optional lightweight DB)
- Docker & Docker Compose
- Visual Studio Code

---

## 🚀 How to Run the Project
1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd DOS_Project_Part1
   ```
2. Build and start all services:
   ```bash
   docker-compose up --build
   ```
3. Execute the CLI:
   ```bash
   docker exec -it <client-container-name> node index.mjs
   ```
4. Follow CLI prompts to search, view info, or purchase.

---





##  Sample Use Cases
- **Search**
  - Topic: `distributed systems`
  - Expected: Books related to distributed systems returned.

- **Info**
  - Item Number: 2
  - Before purchase: Quantity = 5
  - After purchase: Quantity = 4

- **Purchase**
  - Book ID: 2
  - Payment: 50
  - Result: "You bought book: RPCs for Noobs"

---



## 💬 Authors
- Layan Othman
- Nagham Hanini

---

## 📖 References
- Docker Documentation
- Node.js Official Docs
- Axios, Inquirer, Commander Libraries



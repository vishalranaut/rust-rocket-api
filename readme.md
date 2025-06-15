# 🚀 Rust Rocket API

A web API built using [Rocket.rs](https://rocket.rs/) and MongoDB.

---

## 📚 Table of Contents

* [About](#about)
* [Features](#features)
* [Tech Stack](#tech-stack)
* [Getting Started](#getting-started)

  * [Prerequisites](#prerequisites)
  * [Installation](#installation)
  * [Environment Variables](#environment-variables)
  * [Running Locally](#running-locally)
* [Debugging](#debugging)
* [License](#license)

---

## 📖 About

This project provides a backend REST API built in Rust using Rocket.rs and MongoDB.
It includes user routes, integration tests, and a Dockerized setup for local development.

---

## ✨ Features

* Full-featured REST API with Rocket.rs
* MongoDB integration via `mongodb` crate
* Docker support for database setup
* End-to-end tests using isolated test databases
* `.env` configuration and makefile automation

---

## 🛠 Tech Stack

* **Language:** Rust
* **Framework:** Rocket.rs
* **Database:** MongoDB
* **Tools:** Docker, Make, Cargo

---

## 🚀 Getting Started

### ✅ Prerequisites

Make sure you have the following installed:

* [Rust](https://www.rust-lang.org/tools/install)
* [Docker](https://www.docker.com/)
* `make` (installed by default on most Unix systems or via [Chocolatey](https://chocolatey.org/install) on Windows)

---

### 📦 Installation

Clone the repository:

```bash
git clone https://github.com/your-username/rust-rocket-api.git
cd rust-rocket-api
```

---

### 🔐 Environment Variables

Create a `.env` file in the root directory:

```env
MONGO_DB_URI=mongodb://localhost:27017
MONGO_DB_NAME=dev
```

* `MONGO_DB_NAME` can be any name you choose.
* `MONGO_DB_URI` must match the `docker-compose.yml` service URI.

---

### 🖥 Running Locally

To run MongoDB and the API server together:

```bash
make run-local
```

Or manually step-by-step:

```bash
make mongo-start
cargo run
```

---

## 🔎 Debugging

To debug locally:

1. Start the database:

   ```bash
   make mongo-start
   ```

2. Start the server:

   ```bash
   cargo run
   ```

You can then attach a debugger or use breakpoints if supported by your IDE.

---

## 📄 License

This project is licensed under the MIT License.
See the [LICENSE](LICENSE) file for details.

---

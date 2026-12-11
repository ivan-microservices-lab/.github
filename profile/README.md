<p align="center">
  <img src="../banner.jpeg" alt="Ivan Microservices Lab Banner" />
</p>


A testing laboratory and personal sandbox dedicated to designing, building, and experimenting with scalable microservices architectures using **NestJS** and, soon, **Go**.

Maintained with ❤️ by **[@adamnoir](https://github.com/adamnoir)** baybay.

---

## 💡 Why NestJS?

**NestJS** was chosen as the primary framework for this lab due to its **out-of-the-box scalable architecture**, modular design, and developer-friendly experience. Its native support for multiple transport layers (such as TCP and NATS) makes it ideal for rapidly prototyping and structuring distributed systems before introducing high-performance **Go** services into the ecosystem.

---

## 🛠️ Tech Stack & Infrastructure

* **Core Frameworks:** TypeScript, NestJS *(Current)* · Go / Golang *(Upcoming)*
* **Communication & Transport:** TCP, NATS (Message Broker), REST
* **Databases (Polyglot Persistence):** PostgreSQL, MongoDB
* **Containers & Orchestration:** Docker, Kubernetes (K8s)

---

## 📦 Repositories & Services

| Service | Stack | Description | Status |
| :--- | :--- | :--- | :--- |
| **[Client Gateway](https://github.com/ivan-microservices-lab/nestjs-client-gatway)** | `NestJS` · `REST` · `NATS/TCP` | Entry point that routes external HTTP requests to internal microservices. | 🟢 Active |
| **[Products Microservice](https://github.com/ivan-microservices-lab/nestjs-product-ms)** | `NestJS` · `TCP/NATS` | Manages product catalog, inventory, and product-related operations. | 🟢 Active |
| **[Orders Microservice](https://github.com/ivan-microservices-lab/nestjs-orders-ms)** | `NestJS` · `PostgreSQL` · `NATS` | Handles order creation, lifecycle state transitions, and processing. | 🟢 Active |
| **[Orders Details](#)** | `NestJS` `MongoDB` | Extension/module focused on itemized order details and order breakdown. | 🚧 In Progress |
| **[Future Go Service](#)** | `Go` · `NATS` | High-performance microservice planned to expand the polyglot architecture. | 📅 Planned |



---

## 🎯 Goals of this Lab

* **Hybrid Communication Patterns:** Testing synchronous (**TCP**) and asynchronous/event-driven (**NATS**) messaging between independent services.
* **Database per Service:** Implementing polyglot persistence using relational (**PostgreSQL**) and NoSQL (**MongoDB**) databases tailored to each service's domain.
* **Cloud-Native Deployment:** Containerizing services with **Docker** and orchestrating workloads, scaling, and service discovery with **Kubernetes**.
* **Polyglot Backend Evolution:** Combining the structured ecosystem of **NestJS** with the concurrency and speed of **Go**.

---

## 📫 Contact

Feel free to explore the repositories, open issues, or connect with me through my main profile: **[@adamnoir](https://github.com/adamnoir)**.

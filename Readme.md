<h1 align="center">🛡️ ComplianceHub API</h1>
 
<p align="center">
RESTful backend for managing marketplace seller compliance across European markets
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Java-25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Boot-4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"/>
  <img src="https://img.shields.io/badge/Spring_AI-OpenAI-6DB33F?style=for-the-badge&logo=spring&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
</p>

---
 
## 📌 Overview
 
Marketplace sellers in Europe must provide different compliance documents depending on the country they sell in: IDs, business certificates, VAT, product safety or GDPR certificates, and more. Tracking who has sent what, and whether it has been reviewed, quickly becomes chaotic.
 
**ComplianceHub API** centralises that process:
 
- **Sellers** submit and track the documents each marketplace requires
- **Agents** review submissions and follow up on each seller's compliance status
- **Regulation Managers** maintain the regulatory requirements per marketplace
- **Admins** manage users and roles
It also includes **Orion**, an AI compliance copilot built with Spring AI that answers questions about sellers, documents and regulations in natural language, using the API's own data.
 
> Final project of the Ironhack Java Backend Bootcamp (2026).
 
---
 
## 💡 Why I built it
 
Before moving into software development, I spent nearly four years at **Amazon** in Barcelona and Istanbul, on the **Seller Engagement** and **Amazon Ads** teams, working daily with marketplace sellers across Europe.
 
I saw first-hand how much friction compliance creates. Every marketplace asks for different documents, sellers often don't know what is missing, and the teams supporting them have to follow up case by case. ComplianceHub is my answer to that problem from the engineering side: a backend that makes the requirements per marketplace explicit, gives each seller a clear compliance status and lets reviewers work from a single source of truth.
 
That experience inspired the domain model: sellers, regulations per marketplace, document types, review statuses and the roles involved.
 
---
 
## ✨ Key features
 
- 🔐 **Stateless JWT authentication** with Spring Security and **role-based authorization** on every endpoint
- 👥 **Four roles** with scoped permissions: Seller, Agent, Regulation Manager and Admin
- 📄 **Compliance document workflow**: pending / approved / rejected status, 20+ document types and filtering by status, type or seller
- 🌍 **Regulations per marketplace** (15 European marketplaces: UK, FR, DE, ES, IT, …) linked to the documents they require
- ✅ **Seller compliance status**: compliant, non-compliant or pending review
- 🤖 **AI copilot (Orion)**: Spring AI + OpenAI with **tool calling** over the API's services and **conversation memory**
- 🧪 **Demo data loader** and a ready-to-import **Postman collection**
---
 
## 🏗️ Architecture
 
Layered Spring Boot application:
 
```
controller  →  service (interfaces + impl)  →  repository (Spring Data JPA)  →  MySQL
                     ↑
security (JWT filters, SecurityConfig)      tools (Spring AI @Tool methods used by the copilot)
```
 
```
src/main/java/com/example/compliancehubapi
├── controller   # REST endpoints
├── service      # business logic (interfaces + impl), AI chat service
├── repository   # Spring Data JPA repositories
├── model        # JPA entities
├── dto          # request objects (login, role assignment)
├── enums        # compliance status, document status/type, marketplace
├── security     # SecurityConfig, JWT authentication & authorization filters
├── tools        # AI tools exposed to the copilot
├── config       # chat memory configuration
└── demo         # DataLoader with sample data
```
 
### Data model
 
![Class diagram](img.png)
 
- `User` ↔ `Role` – many-to-many
- `User` → `UserProfile` – one-to-one, with embedded `BusinessInfo`
- `User` → `ComplianceDocument` – one-to-many
- `Regulation` ↔ `ComplianceDocument` – many-to-many (documents required by each regulation)
---
 
## 🔐 Security
 
- Login at `POST /api/login` returns a **JWT access token** (valid for 10 minutes)
- Send it in every request: `Authorization: Bearer <token>`
- The session is **stateless**: no server-side sessions
- Passwords are hashed with Spring Security's `PasswordEncoder`
- Access rules are defined per **HTTP method + endpoint + role** in `SecurityConfig`; any endpoint not listed requires authentication
---
 
## 🤖 AI Compliance Copilot – Orion
 
Built with **Spring AI** and OpenAI.
 
- **Tool calling**: the model can call Java methods annotated with `@Tool` to fetch real data: users, profiles, compliance documents, regulations and the current date/time
- **Conversation memory**: keeps the last 20 messages per `conversationId`
- **Scoped behaviour**: a system prompt keeps the assistant focused on seller compliance
Example:
 
```http
GET /orion/compliance_copilot/conv-1?question=Which sellers are pending review in the FR marketplace?
Authorization: Bearer <token>
```
 
---
 
## 📡 API endpoints
 
<details>
<summary><b>Authentication</b></summary>
| Function | Method | Endpoint | Access |
|----------|--------|----------|--------|
| Login | POST | `/api/login` | Public |
 
</details>
<details>
<summary><b>Users</b></summary>
| Function | Method | Endpoint | Access |
|----------|--------|----------|--------|
| Get all users | GET | `/api/users` | Agent |
| Create a new user | POST | `/api/users` | Public |
| Get users by compliance status | GET | `/api/users/compliance-status/{complianceStatus}` | Agent |
| Get user by id | GET | `/api/users/{id}` | Seller, Agent |
| Update user by id | PUT | `/api/users/{id}` | Seller, Agent |
| Delete user by id | DELETE | `/api/users/{id}` | Admin |
 
</details>
<details>
<summary><b>User profiles</b></summary>
| Function | Method | Endpoint | Access |
|----------|--------|----------|--------|
| Get all user profiles | GET | `/api/user-profile` | Agent |
| Create a new user profile | POST | `/api/user-profile` | Public |
| Get user profile by user id | GET | `/api/user-profile/by-user/{userId}` | Seller, Agent |
| Get user profile by id | GET | `/api/user-profile/{id}` | Seller, Agent |
| Update user profile | PUT | `/api/user-profile/{userId}` | Seller |
 
</details>
<details>
<summary><b>Roles</b></summary>
| Function | Method | Endpoint | Access |
|----------|--------|----------|--------|
| Create a new role | POST | `/api/roles` | Admin |
| Add role to user | POST | `/api/roles/add-to-user` | Admin |
| Delete a role by name | DELETE | `/api/roles/delete/roleName` | Admin |
 
</details>
<details>
<summary><b>Regulations</b></summary>
| Function | Method | Endpoint | Access |
|----------|--------|----------|--------|
| Get all regulations | GET | `/api/regulation` | Agent, Regulation Manager |
| Create a new regulation | POST | `/api/regulation` | Regulation Manager |
| Get regulations by marketplace | GET | `/api/regulation/marketplace/{marketplace}` | Regulation Manager |
| Get regulation by id | GET | `/api/regulation/{id}` | Regulation Manager |
| Update regulation by id | PUT | `/api/regulation/{id}` | Regulation Manager |
| Delete regulation by id | DELETE | `/api/regulation/{id}` | Regulation Manager, Admin |
 
</details>
<details>
<summary><b>Compliance documents</b></summary>
| Function | Method | Endpoint | Access |
|----------|--------|----------|--------|
| Get all compliance documents | GET | `/api/compliance-document` | Agent |
| Create a new compliance document | POST | `/api/compliance-document` | Seller |
| Get documents by status | GET | `/api/compliance-document/document-status/{status}` | Agent |
| Get documents by type | GET | `/api/compliance-document/document-type/{type}` | Agent |
| Get documents by user id | GET | `/api/compliance-document/user/{userId}` | Agent |
| Get document by id | GET | `/api/compliance-document/{id}` | Agent |
| Update document by id | PUT | `/api/compliance-document/{id}` | Agent |
| Delete document by id | DELETE | `/api/compliance-document/{id}` | Agent, Admin |
 
</details>
<details>
<summary><b>AI copilot & greeting</b></summary>
| Function | Method | Endpoint | Access |
|----------|--------|----------|--------|
| Copilot greeting | GET | `/orion/hello` | Public |
| Ask the copilot (with memory) | GET | `/orion/compliance_copilot/{conversationId}?question=...` | Authenticated |
| Greeting | GET | `/api/greet` | Public |
| Personal greeting | GET | `/api/greet/personal` | Authenticated |
 
</details>
Any other request requires authentication.
 
---
 
## 🚀 Getting started
 
### Prerequisites
 
- Java 25
- MySQL 8
- An OpenAI API key (for the AI copilot)
- Maven (or use the included wrapper `./mvnw`)
### 1. Clone the repository
 
```bash
git clone https://github.com/Selihelv/portfolio_ComplianceHubAPI.git
cd portfolio_ComplianceHubAPI
```
 
### 2. Create the database
 
```sql
CREATE DATABASE compliance_management_hub;
```
 
### 3. Set your credentials as environment variables
 
```bash
export SPRING_DATASOURCE_USERNAME=root
export SPRING_DATASOURCE_PASSWORD=your_mysql_password
export SPRING_AI_OPENAI_API_KEY=your_openai_api_key
```
 
### 4. Run the application
 
```bash
./mvnw spring-boot:run
```
 
The API starts at `http://localhost:8080`. The schema is created automatically and the **DataLoader** fills it with sample users for every role (admins, agents, regulation managers and sellers), regulations and compliance documents.
 
> ⚠️ `ddl-auto` is set to `create-drop`, so the database is recreated on every start.
 
### 5. Try it with Postman
 
Import `ComplianceHub_API_Collection_Demo.json` into Postman. It contains ready-made requests for every module.
 
---
 
## 🧰 Tech stack
 
| Area | Technologies |
|------|--------------|
| Language | Java 25 |
| Framework | Spring Boot 4, Spring Web MVC, Spring Data JPA, Spring Validation |
| Security | Spring Security, JWT (`java-jwt`) |
| AI | Spring AI, OpenAI |
| Database | MySQL 8, Hibernate |
| Tooling | Maven, Lombok, Spring Boot DevTools, Postman |
 
---
 
## 🔜 Future work
 
1. **Global exception handler** – structured error responses across all endpoints with `@RestControllerAdvice`
2. **Externalised JWT secret and refresh tokens**
3. **Automatic compliance status recalculation** – update a seller's status automatically when an agent reviews one of their documents
4. **Document expiry and renewal** – expiry dates, with automatic flags for sellers whose documents are outdated
5. **Role-scoped AI copilot** – limit the tools and data the copilot can access to the user's role (agents see all sellers, sellers see only themselves)
6. **Automated tests** – unit and integration tests for services, security rules and controllers
7. **API documentation** with OpenAPI / Swagger UI
8. **Frontend client** – a dashboard for sellers and a review queue for agents
---
 
## 🔗 Links
 
- 🎞️ [Presentation slides](https://prezi.com/view/WaeB6wnzuKaIRQCH1N2y)
---
 
## 👤 Author
 
**Selim Helvacı** – Junior Java Backend Developer
[LinkedIn](https://www.linkedin.com/in/hlvcselim/) · [GitHub](https://github.com/Selihelv)
 
Mentor: Salvatore Corsaro (Ironhack)
 

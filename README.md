# Fundraising Campaign Tracker — Project Report

**Student:** UMUTONI Hidaya  
**Course:** Client-Server Technology  
**Domain:** Social Impact  
**Roles:** Organiser, Donor  
**Project Difficulty:** Medium  

---

## 1. Introduction
The **Fundraising Campaign Tracker** is a full-stack web application built using client-server architecture. It allows organisers to create fundraising campaigns with specific financial goals and deadlines, while donors can browse active campaigns and contribute money. 

The system demonstrates the core principles of client-server technology: separation of concerns between the user interface (client), the business logic and validation (server), and persistent data storage (database).

---

## 2. Client-Server Architecture

The system follows a three-tier client-server model:

- **Presentation Tier (Client):** Runs in the user's browser. It renders the interface, collects user input (registration, login, campaign creation, donations), sends asynchronous HTTP requests (`fetch`) to the API, and updates the UI based on server responses.
- **Application Tier (Server):** Built with Django and Django REST Framework (DRF). It handles JWT authentication, validates incoming data, enforces business rules, and coordinates database operations.
- **Data Tier (Database):** SQLite database managed through Django's ORM. The client never accesses the database directly; all access goes through the server.

---

## 3. Request-Response Cycle (Example: Making a Donation)

1. **Donor action:** The donor enters an amount and clicks **Donate** on the client.
2. **Client request:** The browser sends an HTTP `POST /api/donations/` request with a JSON body containing the campaign ID, amount, and optional message, along with the header `Authorization: Bearer <JWT>`.
3. **Authentication:** The Django server verifies the JWT signature.
4. **Validation & Business Rules:** The server checks:
   - The amount is greater than zero.
   - The campaign exists and is still active (not past its deadline).
   - The organiser cannot donate to their own campaign.
   - The donation does not exceed the remaining amount needed to reach the goal.
5. **Database transaction:** Inside a database transaction (`transaction.atomic()` + `select_for_update()`), the server inserts a row into the `donations` table and increments `campaigns.raised_amount`.
6. **Server response:** The server returns `201 Created` with the newly created donation JSON.
7. **Client update:** The client updates the progress bar and shows a thank-you message.

---

## 4. Database Design

### Entities & Relationships

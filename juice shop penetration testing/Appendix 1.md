
## **8.1 Testing Log by Phase**

### **Phase 1: Information Gathering**

| Activity                     | Tool                           | Command/Details                                                                                                                                                 |     |
| :--------------------------- | :----------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| Port Scanning                | Nmap                           | `nmap -sV -p 3000 -A localhost`                                                                                                                                 |     |
| Full Port Scan               | N/A                            | Skipped - target known to run on port 3000 only                                                                                                                 |     |
| Directory Enumeration        | FFuf                           | `ffuf -u http://localhost:3000/FUZZ -w ../SecLists/Discovery/Web-Content/common.txt -o ffuf_results.json`                                                       |     |
| Results Analysis             | jq                             | `cat ffuf_results.json \| jq '.results[] \| select(.status==200) \| select(.length!=75055).url'`                                                                |     |
| Spidering                    | ZAP                            | ZAP automated spider                                                                                                                                            |     |
| Content Discovery            | Burp Suite Pro                 | Content Discovery                                                                                                                                               |     |
| Results Validation           | curl                           | `curl -I http://localhost:3000/ftp` (example)                                                                                                                   |     |
| Subdomain Enumeration        | N/A                            | Skipped (local environment)                                                                                                                                     |     |
| Manual Module Walkthrough    | Browser + Burp                 | Explored by module: Registration/Login/Password/2FA, Profile/Account Management, Product Browsing/Search, Basket/Checkout, Contact/Company pages, Admin Section |     |
| JS File Review               | Browser DevTools + Link Finder | Inspected all `.js` files in Sources tab to identify hidden paths and potential HTTP requests                                                                   |     |
| API Endpoint Discovery       | Burp History                   | Analyzed Burp history from manual exploration and JS-triggered requests; identified API endpoints                                                               |     |
| Dependency Manifest Analysis | Manual                         | Retrieved and analyzed `package.json` from target                                                                                                               |     |
| Dependency Version Inventory | Manual                         | Identified all production dependencies and versions from manifest                                                                                               |     |
| Known Vulnerability Research | Manual                         | Researched CVEs for critical dependencies                                                                                                                       |     |
| WAF/Rate Limit Testing       | Manual                         | Tried 5 failed logins, no lockout; rapid requests, no IP ban                                                                                                    |     |
| Logging/Audit Check          | Manual                         | Checked response headers, error messages; no indication of logging                                                                                              |     |

### **Phase 2: Lightweight Testing**

#### Module: Authentication & Session Management (POST /rest/user/login, POST /api/Users)

#### Request 1: POST /rest/user/login
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| SQLi  | ✅ |  payload `' or 1=1; --  return 200` OK | 
| NoSQLi  | ❌ |  N/A | 
| XSS  | ❌  | N/A | 
| Edge Cases | ✅ | Content-Type supports x-www-form-urlencoded which may bypass some validations  | 
| Rate Limit | ❌ | N/A | 
| Response Inspection | ✅ | `Access-Control-Allow-Origin: *` (CORS misconfiguration), `X-Recruiting: /#/jobs` (hidden path) |
| User Enumeration | ❌ | Same error msgs："Invalid email or password" for both existing and non-existing users |
| Password Policy | ✅ | No password complexity requirements: "1", "123", "password" all accepted |
| Method Tampering | ✅ | OPTIONS returned 204 with Allow: GET,HEAD,PUT,PATCH,POST,DELETE |
| Method Tampering | ❌ | PUT/DELETE/PATCH all returned 500 |
| Header Injection | ❌ | N/A | 


#### Request 2: GET /rest/user/change-password
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| without current password | ✅ |  successfully changed current password and return 200 OK | 
| without Authorization | ✅ | 500 error & information disclosure - Authorization required |
| without cookie | ❌ | N/A | 
| new passwords mismatch | ❌ | N/A | 
| Use other user's authorization | ✅ | successfully changed other user's password and returned 200 OK |
| Use other user's cookie | ❌ | N/A | 
| Header injection| ❌ | N/A | 
| Response Inspection| ❌ | N/A | 
| Method Tampering | ✅ | Password change via GET request exposes sensitive data in URLs (browser history, server logs, referrer headers). Should use POST/PUT instead.|
| Parameter Type Confusion| ❌ | N/A | 
| Super Long Parameter | ❌ | N/A | 
| SQLi  | ✅ |  ❌ | N/A | 
| 改完以后旧token是否仍有效 |❌ | 旧token配current=旧password还能继续change password；新token配current=最新的password能change password | 

#### Request 3: POST /api/Users/
| Test                                            | Result | Suspicious Notes                                                              |
| :---------------------------------------------- | :----- | :---------------------------------------------------------------------------- |
| email is empty                                  | ❌      | N/A                                                                           |
| email is NULL                                   | ✅      | 500 error & information disclosure                                            |
| email field is missing                          | ✅      | Account created `{"status":"success","data":{"username":"","role":"customer"` |
| email too long                                  | ✅      | 500 error & information disclosure                                            |
| password and passwordRepeat mismatch            | ✅      | Account still created                                                         |
| passwordRepeat missing                          | ✅      | Account still created                                                         |
| password missing                                | ✅      | Account still created                                                         |
| password and passwordRepeat missing             | ✅      | Account still created                                                         |
| password too long                               | ✅      | 500 error & information disclosure                                            |
| security question is String type, not JSON type | ✅      | Account still created                                                         |
| security answer is empty                        | ✅      | Account still created                                                         |
| security answer is null                         | ✅      | Account still created                                                         |
| security answer is missing                      | ✅      | Account still created                                                         |
| Content-Type: application/x-www-form-urlencoded | ✅      | Account still created                                                         |
| Method Tampering                                | ❌      | N/A                                                                           |
| SQLI                                            | ✅      | "email":"rrshanshan@gmail.com AND 1=1 -- ", Account still created             |

#### Request 4: POST /rest/user/reset-password
| Test                                        | Result | Suspicious Notes                              |
| :------------------------------------------ | :----- | :-------------------------------------------- |
| brute force the answer of security question | ✅      | successfully reset the password and login in  |


#### Module: User Account Management

#### Request 1:  GET /profile
| Test                | Result | Suspicious Notes                   |
| :------------------ | :----- | :--------------------------------- |
| Without cookie      | ✅      | 500 error & information disclosure |
| With Invalid cookie | ❌      | N/A                                |
| Rate Limit          | ❌      | N/A                                |
| Method Tampering    | ✅      | POST                               |

#### Request 2: POST /profile/image/file
| Test                                                           | Result | Suspicious Notes                                                                                                   |
| :------------------------------------------------------------- | :----- | :----------------------------------------------------------------------------------------------------------------- |
| Upload a png file                                              | ❌      | N/A                                                                                                                |
| Upload a jpg file                                              | ❌      | N/A                                                                                                                |
| Upload same jpg file twice                                     | ❌      | N/A                                                                                                                |
| File field missing                                             | ❌      | N/A                                                                                                                |
| Upload large file                                              | ✅      | 500 error & information disclosure,  MulterError: File too large                                                   |
| Empty file upload                                              | ❌      | N/A                                                                                                                |
| Missing file field                                             | ❌      | 400 file is not passed                                                                                             |
| unexpected form field file -> avatar                           | ✅      | 500 error & information disclosure, MulterError: Unexpected field                                                  |
| multipart/form-data -> JSON                                    | ❌      | 400 file is not passed                                                                                             |
| upload .txt file                                               | ✅      | 500 error & information disclosure, Error: Illegal file type. stronger validation based on file content validation |
| upload empty .txt file                                         | ✅      | 500 error & information disclosure, Error: Illegal file type. stronger validation based on file content validation |
| Invalid method PUT, GET                                        | ❌      | N/A                                                                                                                |
| Without cookie                                                 | ✅      | 500 error & information disclosure                                                                                 |
| With invalid cookie                                            | ✅      | 500 error & information disclosure                                                                                 |
| filename=../../evil.png                                        | ❌      | N/A , Upload succeeded, Image rendered normally                                                                    |
| Upload File with Valid Extension but Script Content (fake.png) | ✅      | 500 error & information disclosure, Error: Illegal file type                                                       |
| Upload File with Double Extension (shell.php.png)              | ❌      | N/A , Upload succeeded, Image rendered normally                                                                    |
| Upload File with Script Content Disguised as Image             | ✅      | 500 error & information disclosure, Error: Illegal file type                                                       |
| Upload malicious SVG file                                      | ✅      | 500 error & information disclosure, Error: Illegal file type                                                       |

#### Request 3: POST http://127.0.0.1:3000/profile
| Test                                                                            | Result | Suspicious Notes                                                |
| :------------------------------------------------------------------------------ | :----- | :-------------------------------------------------------------- |
| username as empty string ""                                                     | ❌      | N/A                                                             |
| username as null                                                                | ❌      | N/A                                                             |
| username field missing                                                          | ❌      | N/A                                                             |
| username with special characters (`Hello 世界 😊 🚀`)                             | ❌      | N/A                                                             |
| username super long                                                             | ✅      | Oversized JWT, Cause HTTP `431 Request Header Fields Too Large` |
| craft username as ````<br>");users=null;\\")<br>```` after static code analysis | ✅      | The chatbot no longer replies                                   |
| CSRF check                                                                      | ✅      | CSRF found                                                      |
| Content-Type: application/json                                                  | ✅      | return 200 ok                                                   |
| Without Token Cookie (logout)                                                   | ✅      | Logout Does Not Revoke Authentication Token                     |
| mass assignment                                                                 | ❌      | N/A                                                             |


#### Module: Product Discovery & Shopping Workflow (GET /rest/products/search?q=)

#### Request 1: GET /rest/products/search?q=
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| Input Fuzzing | ✅  | DOM-XSS |
| SQLI | ✅  | boolean-based blind, time-based blind |
| Authentication Testing without Cookie | ❌ | N/A | 
| Authentication Testing without Authorization | ❌ | N/A | 
| Method Tampering | ❌ | N/A | 
| Header Testing | ❌ | N/A | 
| Response Inspection | ❌ | N/A | 
| Empty Query testing | ❌ | N/A | 
| Large Input testing | ❌ | N/A | 
| Encoding testing | ❌ | N/A | 
| WildCard Testing | ❌ | N/A | 
| Response Inspection | ❌ | N/A | 


#### Request 2: PUT /rest/products/1/reviews
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| Rate Limiting | ❌ | N/A | 
| Content-Type: application/x-www-form-urlencoded | ✅  | 201 Success |
| Method Tampering | ❌ | N/A | 
| Message field missing | ✅  | 201 Success, created with empty message |
| Message is null | ✅  | 201 Success, created with empty message |
| Message is empty string | ✅  | 201 Success, created with empty message |
| Message is super long | ✅ | 500 error & information disclosure  |
| Message with special characters `!@#$%^&*()_+-=[]{};:'\",.<>/? `| ✅  | 201 Success |
| Message with special characters `Hello 世界 😊 🚀` | ✅  | 201 Success |
| Message with special characters `test \"quote\" \\ slash \n newline \t tab`  | ✅  | 201 Success |
| Message with special characters `<b>bold</b> & <script>alert(1)</script>` | ✅  | 201 Success |
| Message with special characters `test1\ntest2\n\test3\n` | ✅  | 201 Success |
| Message with special characters `test\ttab` | ✅  | 201 Success |
| Author field missing | ✅  | 201 Success, created with no author |
| Author is null | ✅  | 201 Success, created with no author |
| Author is empty string | ✅  | 201 Success, created with no author |
| Author is super long | ✅ | 500 error & information disclosure |
| Author with special characters | ✅  | 201 Success |
| With random author name | ❌ | N/A | 
| Without authorization header | ❌ | N/A | 
| Without cookie | ❌ | N/A | 
| With other victim's cookie |  ✅  | Successfully leave a comment in the victim's account  with attacker's name|
| IDOR Testing | ❌ | N/A | 


#### Request 3: GET /rest/basket/{id}
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| IDOR Testing | ✅  | Can visit other user's basket by modifying basket id |
| Without Authorization Header | ❌ | 401 Unauthorized | 
| Invalid Authorization Header | ❌ | 401 Unauthorized | 
| Without Cookie | ❌ | 200 OK | 
| With invalid Cookie | ❌ | 200 OK | 
| Non-existent ID (e.g., -1, 0, 11111111111111111111)| ✅  | 200 {"status":"success","data":null} |
| SQLI (e.g, 1 OR 1=1, 1%20OR%201=1) | ✅  | 200 {"status":"success","data":null} |
| Non-numeric ID (e.g, 1abc, abc) | ✅  | Input validation observation |
| Method Tampering | ❌ | N/A | 
| Missing ID | ✅ | 500 error & information disclosure |
| Rate Limit | ❌ | N/A | 

#### Request 4: POST http://localhost:3000/api/BasketItems/
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| ProductId missing | ✅ | 500 error & information disclosure |
| Invalid ProductId | ❌ | N/A | 
| BasketId missing | ❌ | N/A | 
| Other User's BasketId  | ❌ | N/A | 
| Invalid quantity (< 0)  | ✅ | total price decreases |
| Decimal quantity (1.2) | ✅ | no round up/down |
| boolean quantity (true, false) | ✅ | true->1, false->0 |
| quantity empty string | ✅ | convert to 0 |
| quantity is null | ✅ | convert to 0 |
| quantity is array `[5]` | ✅ | convert to 5 |
| quantity is array `[5, 6]` | ✅ |  {"error":"We are out of stock! Sorry for the inconvenience."} |
| quantity is object {"a":5} | ✅ |  {"error":"We are out of stock! Sorry for the inconvenience."} |
| quantity is Scientific Notation (1e2, 1e2) | ❌ | N/A | 
| quantity is Numeric Values (Infinity, Infinity, NaN) | ❌ | N/A | 
| quantity has whitespace / Trim Issue (" ", " 5 ", "\t5\n") | ❌ | N/A | 
| Extra Parameter Injection ("price":0, "userId":999, "isAdmin":true |  ❌ | N/A | 
| quantity is Large Payload ("quantity": "A".repeat(10000) | ❌ | N/A | 
| duplicate quantity | ✅ | the value of last quantityId is accepted |
| duplicate productId |  ✅ | the value of last productId is accepted |
| Non-numeric quantity (e.g, 1abc, abc) | ✅  | 500 error & information disclosure |
| Non-numeric basketId (e.g, 1abc, abc) | ✅  | 500 error & information disclosure |
| Non-numeric productId (e.g, 1abc, abc) | ✅  | 500 error & information disclosure |
| No Authorization Header | ❌ | 401 Unauthorized | 
| Other User's Authorization | ❌ | 401 Unauthorized | 
| No cookie | ❌ | 200 OK | 
| Method Tampering | ❌ | N/A | 
| Content-Type: application/x-www-form-urlencoded | ❌ | N/A | 

#### Request 5: DELETE /api/BasketItems/{id}
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| Method Tampering | ✅  | GET, PUT |
| Without Authorization Header | ❌ | 401 Unauthorized | 
| Without Cookie | ❌ | N/A | 
| No id | ✅  | 500 error & information disclosure |
| Non-existent ID | ❌ | 404 Not Found | 
| IDOR | ✅  | A can delete B's basketItem by modifying basketItem Id in A's own session |
| ID Type Confusion ("78") | ❌ | N/A | 
| Path Traversal & Encoding (/api/BasketItems/%31, /api/BasketItems/%2531, /api/BasketItems/../1 | ❌ | N/A | 
| Large ID (999999999999) | ❌ | N/A | 
| Duplicate id (10?id=10&id=11) | ❌ | N/A | 
| Delete same item twice second request behavior | ❌ | N/A | 


#### Request 6: PUT http://localhost:3000/api/BasketItems/{id}
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| Invalid quantity (< 0)  | ✅ | total price decreases |
| String quantity ("5", "10") | ❌ | Convert to integer automatically | 
| Decimal quantity (1.2) | ✅ | no round up/down |
| Boolean quantity (true, false) | ✅ | Convert to integer automatically true -> 1, false -> 0 | 
| Null quantity | ✅ | no quantity displayed on the basket page |
| No quantity | ❌ | N/A | 
| quantity empty string | ✅ | no quantity displayed on the basket page |
| array quantity `[5]` |  ✅ |  Number([5]) → 5 |
| object quantity {"a":5} | ✅ | {"error":"We are out of stock! Sorry for the inconvenience."} |
| Quantity type conversion  (" 5 ", "\n5\n", "\t5\t") | ❌ | whitespace trimmed / numeric coercion |
| scientific notation quantity `-1e99`| ✅  | huge negative total |
| IDOR | ✅  | A can update B's basketItem by modifying basketItem Id in A's own session |
| Duplicate quantity  {"quantity": 1, "quantity":"-20", "quantity": 30} | ❌ |  last value accepted | 
| Rate limiting | ❌ | N/A | 
| Method Tampering | ❌ | N/A | 
| Delete same item twice second request behavior | ❌ | N/A | 
| Duplicate id (10?id=10&id=11) | ❌ | N/A | 
| Malformed body {"quantity":5 | 500 error & information disclosure |
| Extra field {"quantity":5,"price":0} | ❌ | N/A | 


#### Request 7: GET /api/Addresss/{id}
| Test | Result | Suspicious Notes |
|:---|:---|:---|
| id exist in current user account  | ❌ | N/A | 
| id non-exist in current user account | ❌ | {"status":"error","data":"Malicious activity detected."} | 
| Rate Limit | ❌ | N/A | 
| Without Authorization Header | ❌ | 401 | 
| Without Cookie | ❌ | still work | 
| IDOR | ❌ | N/A | 
| String id | ❌ | N/A | 
| Duplicate id (7?id=3, 7?id=3&id=9) | ❌ | N/A | 
| Empty string id ("", " ")| ❌ | 400 {"status":"error","data":"Malicious activity detected."} | 
| Negative id (-7) | ❌ | 400 {"status":"error","data":"Malicious activity detected."} |
| Decimal id (7.2) | ❌ | 400 {"status":"error","data":"Malicious activity detected."} |
| Large id (999999999999) | ❌ | 400 {"status":"error","data":"Malicious activity detected."} |
| Scientific notation id (1e3) | ❌ | 400 {"status":"error","data":"Malicious activity detected."} |
| array id `[7]` | ❌ | 400 {"status":"error","data":"Malicious activity detected."} | 


#### Request 8: POST /rest/basket/{id}/checkout
| Test                                                       | Result | Suspicious Notes                                        |
| :--------------------------------------------------------- | :----- | :------------------------------------------------------ |
| Without Authorization Header                               | ❌      | 401 Unauthorized                                        |
| Without Cookie                                             | ❌      | N/A                                                     |
| IDOR                                                       | ✅      | Can checkout other user's basket by modifying basket id |
| Checkout the same basket twice the second request behavior | ✅      | Get different order confirmation number each time       |
| Content-Type: application/x-www-form-urlencoded            | ✅      | Success too                                             |
| String basket id                                           | ✅      | 500 error & information disclosure                      |
| Array basket id                                            | ✅      | 500 error & information disclosure                      |
| Path traversal id                                          | ✅      | 500 error & information disclosure                      |
| Empty String basket id                                     | ✅      | 500 error & information disclosure                      |
| Negative String id                                         | ✅      | 500 error & information disclosure                      |
| Decimal String id                                          | ✅      | 500 error & information disclosure                      |
| Large String id                                            | ✅      | 500 error & information disclosure                      |
| Scientific notation id (1e3)                               | ✅      | 500 error & information disclosure                      |
| Method Tampering                                           | ❌      | N/A                                                     |


#### Module: Privacy & Data Rights



#### Module: Customer Interaction & Support

#### Request 1: POST /api/Feedbacks

| Test                         | Result | Suspicious Notes |
| :--------------------------- | :----- | :--------------- |
| Without Authorization Header | ❌      | 401 Unauthorized |



#### Module: Public Content & Marketing Features


#### Module: Web3 / Blockchain Features


#### Module: Administrative Functions


#### Module: File Storage & Auxiliary Services

#### Request 1: GET /ftp/

| Test                                                                    | Result | Suspicious Notes                                                          |     |
| :---------------------------------------------------------------------- | :----- | :------------------------------------------------------------------------ | --- |
| Access `/ftp/` without authentication                                   | ✅      | Directory listing is exposed to unauthenticated users                     |     |
| Access `/ftp/` without token cookie                                     | ✅      | No access control enforced on FTP directory listing                       |     |
| Enumerate files from directory listing                                  | ✅      | Internal file names and structure are disclosed                           |     |
| Direct access to exposed sensitive file (`incident-support.kdbx`)       | ✅      | Sensitive credential database file is downloadable                        |     |
| Access backup file via encoded null byte (`.bak%2500.md`)               | ✅      | File extension restriction can be bypassed                                |     |
| Access internal rule/config file via encoded null byte (`.yml%2500.md`) | ✅      | Internal detection/security rule file is exposed                          |     |
| Access arbitrary non-`.md` file via encoded null byte (`.gg%2500.md`)   | ✅      | Bypass is generic and not limited to a single file type                   |     |
| CSRF relevance check                                                    | N/A    | Endpoint is publicly accessible; CSRF is not the primary security concern |     |
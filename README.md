# Burp-Suite-linux-Web-Application-Security-Testing
A practical web application security testing project using Burp Suite Community Edition in Kali Linux. Includes HTTP interception, request analysis, Repeater, Intruder, XSS and SQL injection testing using OWASP Juice Shop.
# Web Application Security Testing Using Burp Suite

## 1. Introduction

Burp Suite is a web application security testing platform developed by PortSwigger. It is widely used by cybersecurity professionals and penetration testers to identify and analyze security vulnerabilities in web applications.

This project demonstrates practical web application security testing using Burp Suite Community Edition in Kali Linux.

The project uses OWASP Juice Shop, an intentionally vulnerable web application, as the target environment. Different Burp Suite modules are used to intercept HTTP requests, analyze server responses, modify parameters, and perform basic security testing.

## 2. Project Objectives

The main objectives of this project are:

- To understand the working of Burp Suite.
- To install and configure Burp Suite in Kali Linux.
- To understand HTTP and HTTPS communication.
- To intercept and analyze HTTP requests and responses.
- To configure browser proxy settings.
- To understand the Target and Site Map modules.
- To perform manual request testing using Repeater.
- To perform basic input testing using Intruder.
- To understand Cross-Site Scripting (XSS).
- To understand SQL Injection testing.
- To document security observations and recommendations.

## 3. Tools and Technologies Used

| Tool / Technology | Purpose |
|---|---|
| Kali Linux | Penetration testing operating system |
| Burp Suite Community Edition | Web application security testing |
| OWASP Juice Shop | Intentionally vulnerable target application |
| Docker | Running the target application |
| Firefox / Burp Browser | Accessing the web application |
| HTTP / HTTPS | Web communication protocols |

## 4. Lab Environment

The project was conducted in a controlled laboratory environment.

**Testing machine:** Kali Linux

**Security testing tool:** Burp Suite Community Edition

**Target application:** OWASP Juice Shop

**Target address:** `http://127.0.0.1:3000`

**Application deployment:** Docker container

**Proxy listener:** `127.0.0.1:8080`

### 4.1 Lab Architecture

The testing environment consists of Kali Linux running Burp Suite and OWASP Juice Shop locally.

```text
+--------------------------------------+
|              Kali Linux              |
|                                      |
|  +--------------------------------+  |
|  |          Web Browser           |  |
|  +---------------+----------------+  |
|                  |                   |
|                  v                   |
|  +--------------------------------+  |
|  |          Burp Suite            |  |
|  |       Proxy 127.0.0.1:8080      |  |
|  +---------------+----------------+  |
|                  |                   |
|                  v                   |
|  +--------------------------------+  |
|  |         OWASP Juice Shop       |  |
|  |       127.0.0.1:3000           |  |
|  +--------------------------------+  |
|                                      |
+--------------------------------------+
```

**Screenshot 01 – Lab Environment**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/d6f60564-90e6-4f47-bb0e-7d3180bfd525" />


## 5. Introduction to Burp Suite

Burp Suite is an intercepting proxy that allows security testers to inspect and manipulate communication between a browser and a web server.

### 5.1 Important Burp Suite Modules

| Module | Description |
|---|---|
| Proxy | Intercepts HTTP and HTTPS traffic |
| Target | Displays application structure and scope |
| Repeater | Manually modifies and resends requests |
| Intruder | Performs automated input testing |
| Decoder | Encodes and decodes data |
| Comparer | Compares two data sets |
| Sequencer | Analyzes the randomness of tokens |

**Screenshot 02 – Burp Suite Main Dashboard**

<img width="1000" height="511" alt="image" src="https://github.com/user-attachments/assets/b51715a0-1bce-4c38-b7f8-2db23f144daf" />


## 6. Installation and Configuration

### 6.1 Update Kali Linux

```bash
sudo apt update
sudo apt upgrade -y
```

### 6.2 Install Burp Suite

Download Burp Suite Community Edition from:

https://portswigger.net/burp/communitydownload

Alternatively:

```bash
sudo apt install burpsuite -y
```

Launch Burp Suite:

```bash
burpsuite
```

Select Temporary Project, Use Burp Defaults, and Start Burp.

**Screenshot 03 – Burp Suite Installation**



### 6.3 Install Docker

```bash
sudo apt install docker.io -y
sudo systemctl enable --now docker
```

### 6.4 Download OWASP Juice Shop

```bash
sudo docker pull bkimminich/juice-shop
```

### 6.5 Start OWASP Juice Shop

```bash
sudo docker run -d \
--name juice-shop \
-p 127.0.0.1:3000:3000 \
bkimminich/juice-shop
```

Verify the running container:

```bash
sudo docker ps
```

Open the application:

```text
http://127.0.0.1:3000
```

**Screenshot 04 – OWASP Juice Shop Running**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/c225bd74-74a4-4a1a-9107-3fb5afeb65a8" />


## 7. Proxy Configuration

Burp Suite Proxy works as an intermediary between the browser and the target web application.

### 7.1 Proxy Listener Configuration

Navigate to:

Proxy → Proxy Settings → Proxy Listeners

Verify the following configuration:

| Configuration | Value |
|---|---|
| Interface | 127.0.0.1 |
| Port | 8080 |
| Status | Running |

### 7.2 Browser Configuration

Use Burp Suite's built-in browser:

Proxy → Intercept → Open Browser

The built-in browser is already configured to communicate through Burp Proxy.

**Screenshot 05 – Proxy Listener Configuration**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/6e257bd1-c71f-4fa7-8e1d-71c540d06ae4" />


## 8. HTTP Request Interception

HTTP interception is one of the main features of Burp Suite.

### Procedure

1. Open Burp Suite.
2. Navigate to Proxy → Intercept.
3. Enable Intercept.
4. Open the built-in browser.
5. Visit the Juice Shop application.
6. Refresh the page.
7. Observe the intercepted HTTP request.
8. Click Forward to send the request to the server.

Example HTTP request:

```http
GET / HTTP/1.1
Host: 127.0.0.1:3000
User-Agent: Mozilla/5.0
Accept: text/html
```

**Screenshot 06 – HTTP Request Interception**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/9970d302-a2ce-47dc-909d-78e9e5623f10" />


## 9. HTTP Request and Response Analysis

Navigate to:

Proxy → HTTP History

Analyze the captured HTTP requests and corresponding server responses.

Important fields include:

- HTTP Method
- Request URL
- Host
- User-Agent
- Cookies
- HTTP Status Code
- Response Headers
- Response Body

### Common HTTP Status Codes

| Status Code | Description |
|---|---|
| 200 | OK |
| 301 | Moved Permanently |
| 302 | Found / Redirect |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

**Screenshot 07 – HTTP History Analysis**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/b2df19d0-6560-4800-94c6-922dcea7f3fc" />


## 10. Target and Scope Configuration

The Target module helps identify the structure of the web application.

### Procedure

1. Open the Target tab.
2. Navigate to Site Map.
3. Locate the Juice Shop application.
4. Add the application to the testing scope.
5. Verify that the target address is correct.

Target scope:

```text
http://127.0.0.1:3000
```

**Screenshot 08 – Target Scope and Site Map**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/71f3ca4a-f390-4145-ba9f-4a02ec44cdef" />


## 11. Repeater Module Testing

Burp Repeater is used to modify and resend HTTP requests manually.

### Procedure

1. Open Proxy → HTTP History.
2. Select a request.
3. Right-click and choose Send to Repeater.
4. Open the Repeater tab.
5. Modify the request parameter.
6. Click Send.
7. Observe the server response.
8. Compare the original and modified responses.

Example:

```http
GET /rest/products/search?q=apple HTTP/1.1
Host: 127.0.0.1:3000
```

Modify the search parameter:

```text
q=orange
```

Observe changes in the response body, status code, and other relevant information.

**Screenshot 09 – Repeater Testing**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/e6ddaeb4-fa0d-4c28-b690-5e8b4edb8863" />


## 12. Cross-Site Scripting (XSS) Testing

Cross-Site Scripting is a web security vulnerability in which an application improperly handles untrusted input, potentially allowing JavaScript to execute in another user's browser.

### Testing Procedure

1. Open OWASP Juice Shop.
2. Locate the search functionality.
3. Enter a test input.
4. Capture the HTTP request in Burp Suite.
5. Inspect how the application processes the input.
6. Check whether the input is reflected, encoded, filtered, or executed.
7. Record the actual result.

Test payload:

```html
<script>alert('XSS Test')</script>
```

### Observation

Record whether the application safely handles the input or allows script execution.

A reflected string alone is not sufficient evidence of an XSS vulnerability.

**Screenshot 10 – XSS Testing**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/9099cbb8-b39f-4e20-8e5a-1694dea8b176" />


## 13. SQL Injection Testing

SQL Injection occurs when an application improperly handles user input in database queries.

### Testing Procedure

1. Open the Juice Shop login page.
2. Enter a controlled SQL injection test string in the username or email field.
3. Enter a dummy password.
4. Submit the login form.
5. Capture the POST request using Burp Proxy.
6. Send the request to Repeater.
7. Analyze the server response.
8. Compare the result with a normal unsuccessful login.

Example test input:

```text
' OR 1=1--
```

### Observation

Record the response, authentication behavior, and any evidence of improper SQL query handling.

Do not declare a successful SQL Injection finding without sufficient evidence.

**Screenshot 11 – SQL Injection Testing**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/e8956d84-57cf-4f0e-96b9-5518ece783de" />


## 14. Intruder Module Testing

Burp Intruder is used to send multiple requests with different input values.

### Testing Procedure

1. Select a request from HTTP History.
2. Right-click and select Send to Intruder.
3. Open the Intruder tab.
4. Select a harmless search parameter.
5. Mark the parameter as a payload position.
6. Open the Payloads section.
7. Enter a list of test values.
8. Start the attack.
9. Analyze the results.

Example test values:

```text
apple
orange
banana
grape
```

Compare response status codes, response lengths, and response content.

**Screenshot 12 – Intruder Payload Configuration**

<img width="1000" height="625" alt="image" src="https://github.com/user-attachments/assets/845a695a-b57f-4de5-bea2-164503bf3725" />

### Security Recommendations

- Validate all user inputs.
- Use parameterized SQL queries.
- Implement proper output encoding.
- Apply secure session management.
- Configure appropriate security headers.
- Avoid exposing sensitive information.
- Follow secure authentication practices.
- Perform regular web application security testing.

## 15. Conclusion

This project provided practical experience in web application security testing using Burp Suite Community Edition in Kali Linux.

The practical exercises demonstrated how to intercept HTTP traffic, analyze requests and responses, configure application scope, modify requests using Repeater, and perform controlled input testing using Intruder.

The project also introduced important web application vulnerabilities, including Cross-Site Scripting and SQL Injection.

Overall, this project improved my understanding of HTTP communication, web application security testing, vulnerability identification, and security assessment documentation.

## 16. References

1. PortSwigger Burp Suite Documentation: https://portswigger.net/burp/documentation
2. Burp Suite Community Edition: https://portswigger.net/burp/communitydownload
3. OWASP Juice Shop: https://owasp.org/www-project-juice-shop/
4. OWASP Top 10: https://owasp.org/www-project-top-ten/

---

## Project Information

**Project Name:** Web Application Security Testing Using Burp Suite

**Category:** Cybersecurity / Web Application Penetration Testing

**Platform:** Kali Linux

**Testing Tool:** Burp Suite Community Edition

**Target:** OWASP Juice Shop

**Author:** Mahesh Koli

**Note:** All testing is performed in a controlled local laboratory environment for educational purposes.

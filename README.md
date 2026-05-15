# HTTP-in-Detail-TryHackMe-Cybersecurity-Learning-Journey
I just completed HTTP in Detail room on TryHackMe! Learn about how you request content from a web server using the HTTP protocol

# HTTP in Detail — TryHackMe 

```text
http-in-detail/
│
├── README.md
├── writeup.md
├── commands-reference.md
├── status-codes.md
├── security-notes.md
├── cheat-sheet.md
└── screenshots/
    ├── http-request.png
    ├── http-response.png
    ├── curl-commands.png
    ├── headers-analysis.png
    └── https-certificate.png
```

---

# README.md

```markdown
# HTTP in Detail - TryHackMe

## Overview
This repository documents my completion of the **HTTP in Detail** room on TryHackMe. This module provided a practical understanding of HTTP/HTTPS communication, request and response structures, methods, headers, cookies, status codes, web security implications, and troubleshooting techniques.

---

# Learning Objectives

- Understand HTTP protocol fundamentals
- Analyze request/response communication
- Learn common HTTP methods
- Understand HTTP headers and cookies
- Explore session management
- Learn HTTPS encryption fundamentals
- Practice web enumeration techniques
- Build practical web security knowledge

---

# Skills Developed

## Web Fundamentals
- HTTP request crafting
- HTTP response analysis
- Header inspection
- Cookie management
- Session understanding
- DNS and routing awareness

## Security Skills
- Web reconnaissance
- Session security analysis
- HTTPS validation
- Enumeration methodology
- API interaction basics
- Security troubleshooting

---

# Tools Used

- curl
- OpenSSL
- Browser Developer Tools
- nslookup
- dig
- ping
- traceroute
- Burp Suite (optional)
- Wireshark (optional)

---

# Career Relevance

Useful for:
- SOC Analysts
- Web Security Analysts
- Penetration Testers
- Bug Bounty Hunters
- Network Administrators
- Blue Team Analysts
- Incident Responders

---

# Key Takeaway
A strong understanding of HTTP is foundational for:
- Web security
- Application security
- API security
- Reconnaissance
- Authentication analysis
- Secure communications
```

---

# writeup.md

````markdown
# HTTP in Detail Room Walkthrough

## What is HTTP?
HTTP (HyperText Transfer Protocol) is the protocol used for communication between clients (browsers) and web servers.

---

# Basic HTTP Request Structure

```http
GET / HTTP/1.1
Host: example.com
User-Agent: Mozilla/5.0
Accept: text/html
````

### Components:

* Method
* Path
* Version
* Headers
* Optional body

---

# Common HTTP Methods

| Method  | Purpose                |
| ------- | ---------------------- |
| GET     | Retrieve resources     |
| POST    | Submit data            |
| PUT     | Update resources       |
| DELETE  | Remove resources       |
| HEAD    | Retrieve headers only  |
| OPTIONS | List supported methods |
| PATCH   | Partial updates        |

---

# HTTP Response Structure

```http
HTTP/1.1 200 OK
Server: Apache
Content-Type: text/html
Content-Length: 1234
Set-Cookie: sessionid=abc123
```

---

# Common Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 301  | Moved Permanently     |
| 302  | Redirect              |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 500  | Internal Server Error |
| 503  | Service Unavailable   |

---

# Core Commands Practiced

## Retrieve page content

```bash
curl http://example.com
```

## View headers only

```bash
curl -I http://example.com
```

## Verbose request

```bash
curl -v http://example.com
```

## HTTPS request

```bash
curl https://example.com
```

## Ignore invalid certificate

```bash
curl -k https://example.com
```

## POST request

```bash
curl -X POST -d "username=admin&password=admin" http://example.com/login
```

## Custom headers

```bash
curl -H "User-Agent: CustomAgent" http://example.com
```

## OPTIONS request

```bash
curl -X OPTIONS http://example.com -i
```

---

# Cookies & Sessions

## Server sends:

```http
Set-Cookie: sessionid=xyz123
```

## Client returns:

```http
Cookie: sessionid=xyz123
```

### Security Implications:

* Session hijacking
* Cookie theft
* Authentication bypass
* Persistence tracking

---

# HTTPS Fundamentals

## Security Features:

* Encryption
* Authentication
* Integrity
* Confidentiality

---

## SSL/TLS Certificate Inspection

```bash
openssl s_client -connect example.com:443
```

---

# DNS & Connectivity

## DNS Lookup

```bash
nslookup example.com
dig example.com
```

## Connectivity Testing

```bash
ping example.com
traceroute example.com
```

---

# Header Analysis

Common headers:

* Host
* User-Agent
* Accept
* Cookie
* Authorization
* Content-Type
* Set-Cookie
* Location
* Server

---

# Security-Relevant Observations

## Information Disclosure:

```http
Server: Apache/2.4.41
X-Powered-By: PHP/8.1
```

## Potential Risks:

* Version disclosure
* Session weakness
* Plaintext transmission
* Misconfigured redirects
* Weak TLS

---

# Practical Enumeration Workflow

```bash
nslookup target.com
curl -I http://target.com
curl -v http://target.com
curl -X OPTIONS http://target.com
openssl s_client -connect target.com:443
```

---

# Lessons Learned

* HTTP is essential for web communications
* HTTPS secures traffic via TLS
* Headers reveal useful intelligence
* Cookies manage sessions
* Proper enumeration improves security testing
* Understanding protocol behavior strengthens both offensive and defensive security skills

````

---

# commands-reference.md

```markdown
# HTTP Commands Reference

## Curl Basics
```bash
curl URL
curl -I URL
curl -v URL
curl -k URL
curl -L URL
curl -O URL
````

## HTTP Methods

```bash
curl -X GET URL
curl -X POST URL
curl -X PUT URL
curl -X DELETE URL
curl -X OPTIONS URL
curl -X HEAD URL
```

## Data Submission

```bash
curl -d "data=value" URL
curl -F "file=@file.txt" URL
```

## Headers

```bash
curl -H "Header: value" URL
curl -A "UserAgent" URL
curl --cookie "name=value" URL
curl --cookie-jar cookies.txt URL
```

## Security

```bash
openssl s_client -connect host:443
```

## DNS

```bash
nslookup domain
dig domain
```

## Troubleshooting

```bash
ping host
traceroute host
```

````

---

# status-codes.md

```markdown
# HTTP Status Codes Cheat Sheet

## 1xx Informational
- 100 Continue

## 2xx Success
- 200 OK
- 201 Created
- 204 No Content

## 3xx Redirection
- 301 Moved Permanently
- 302 Found
- 304 Not Modified

## 4xx Client Errors
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 405 Method Not Allowed

## 5xx Server Errors
- 500 Internal Server Error
- 502 Bad Gateway
- 503 Service Unavailable
- 504 Gateway Timeout
````

---

# security-notes.md

```markdown
# HTTP Security Notes

## Risks of HTTP
- Plaintext communication
- Credential interception
- Session hijacking
- Man-in-the-middle attacks

---

# HTTPS Benefits
- Encryption
- Certificate validation
- Data integrity
- Secure authentication

---

# Common Attack Vectors
- Session fixation
- Cookie theft
- Header manipulation
- Open redirects
- Sensitive information disclosure
- Weak TLS configuration

---

# Defensive Best Practices
- Force HTTPS
- Secure cookies
- HSTS
- Proper authentication
- Header hardening
- Server version obfuscation
```

---

# cheat-sheet.md

````markdown
# Quick HTTP Cheat Sheet

## Most Useful Commands
```bash
curl -I URL
curl -v URL
curl -X OPTIONS URL
curl -X POST -d "data" URL
openssl s_client -connect host:443
nslookup domain
dig domain
````

---

# Pentesting Essentials

```bash
curl -H "User-Agent: Custom" URL
curl --cookie "sessionid=value" URL
curl -L URL
curl -k https://URL
```

---

# Troubleshooting Essentials

```bash
ping host
traceroute host
curl -v URL
```

````

---

# GitHub Upload Commands

```bash
git init
git add .
git commit -m "Added HTTP in Detail TryHackMe professional writeup"
git branch -M main
git remote add origin YOUR_REPO_URL
git push -u origin main
````

---

# Optional Enhancements

* Add screenshots from TryHackMe labs
* Include Burp Suite examples
* Add API security notes
* Expand with OWASP web testing basics
* Add web enumeration methodologies
* Include practical authentication testing

---

# Portfolio Value

This repository demonstrates:

* Web fundamentals knowledge
* HTTP/HTTPS protocol understanding
* Security awareness
* Practical command-line proficiency
* Web reconnaissance skills
* Cybersecurity documentation ability
* Professional portfolio development

---

# Author

**Salah Al Salti**
Cybersecurity Learner | SOC Analyst Path | TryHackMe & Hack The Box Enthusiast

---

# Disclaimer

This repository is for educational purposes only. All activities were performed in legal lab environments such as TryHackMe.
My LinkedIn: [https://www.linkedin.com/feed/update/urn:li:activity:7461009564658864129/]



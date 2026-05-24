# Advanced Threat Detection & Web Security Enhancements

## 📌 Project Overview
This project focuses on implementing advanced cybersecurity measures to improve the security of a web application and its APIs. The project includes intrusion detection, API hardening, authentication mechanisms, rate limiting, security headers, and Content Security Policy (CSP) implementation to protect against common cyber threats such as brute-force attacks, unauthorized access, and Cross-Site Scripting (XSS).

---

# 🎯 Objectives
- Implement real-time intrusion detection and monitoring.
- Secure API endpoints from unauthorized access.
- Prevent brute-force attacks using rate limiting.
- Configure secure CORS policies.
- Implement CSP and HSTS security headers.
- Improve overall web application security.

---

# 🛠️ Technologies Used

| Component | Technology |
|----------|-------------|
| Operating System | Linux |
| Backend Framework | Node.js |
| Web Framework | Express.js |
| Security Middleware | Helmet.js |
| Rate Limiting | express-rate-limit |
| Authentication | JWT / API Key |
| Intrusion Detection | Fail2Ban |
| API Testing | Postman |
| Code Editor | VS Code |

---

# 📂 Project Features

## 1️⃣ Intrusion Detection & Monitoring
- Installed and configured Fail2Ban on Linux.
- Monitored failed login attempts in real time.
- Automatically blocked suspicious IP addresses.
- Configured retry limits and ban duration.

### Fail2Ban Security Benefits
- Prevents brute-force attacks.
- Monitors unauthorized access attempts.
- Enhances server security.

---

# 2️⃣ API Security Hardening

## 🔒 Rate Limiting
Implemented `express-rate-limit` middleware to restrict repeated API requests from a single IP address.

### Features
- Prevents brute-force attacks.
- Protects against spam requests.
- Reduces Denial-of-Service (DoS) attacks.

### Example
```javascript
const rateLimit = require("express-rate-limit");

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  message: "Too many requests, please try again later."
});

app.use(limiter);

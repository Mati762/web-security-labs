# Challenge: Exposed Metrics

## 📌 Details
- **Category:** Information Disclosure
- **Difficulty:** ⭐ (1/6)
- **Target Endpoint:** `/metrics`
- **Tools Used:** Browser / Burp Suite

---

## 🔍 Vulnerability Description
The application exposes internal operational metrics designed for collection by monitoring systems (specifically Prometheus). Access to this endpoint is left publicly accessible without any authentication or authorization checks, allowing unauthenticated attackers to gather technical intelligence about the system.

---

## ⚙️ Exploitation Steps

1. Launched OWASP Juice Shop in a Docker container on `http://localhost:3000`.
2. Sent a `GET` request to the `/metrics` endpoint manually or via Burp Suite:
   ```http
   GET /metrics HTTP/1.1
   Host: localhost:3000

# Web Security Labs & Write-ups

Repozytorium zawierające moje notatki i raporty z nauki bezpieczeństwa aplikacji webowych, analizy podatności według standardu OWASP oraz pracy z narzędziami sieciowymi.

### Środowisko testowe
* **System:** Kali Linux (maszyna wirtualna VirtualBox)
* **Narzędzia:** Burp Suite Community Edition, DevTools
* **Poligony:** OWASP Juice Shop (uruchamiany lokalnie w Dockerze)

---

### Rozwiązane wyzwania (OWASP Juice Shop)

| Poziom | Nazwa zadania | Kategoria OWASP | Metoda | Raport |
| :---: | :--- | :--- | :---: | :---: |
| ⭐ | Error Handling | Security Misconfiguration | Test manualny | [Czytaj write-up](juice-shop/01-security-misconfiguration/error-handling/writeup.md) |
| ⭐ | Missing Encoding | Security Misconfiguration | DevTools | [Czytaj write-up](juice-shop/01-security-misconfiguration/missing-encoding/writeup.md) |
| ⭐ | DOM XSS | Cross-Site Scripting (XSS) | Test manualny | [Czytaj write-up](juice-shop/02-xss/dom-xss/writeup.md) |
| ⭐ | Bonus Payload | Cross-Site Scripting / HTML Injection | Test manualny | [Czytaj write-up](juice-shop/02-xss/bonus-payload/writeup.md) |
| ⭐ | Zero Stars | Improper Input Validation | Burp Suite Proxy | [Czytaj write-up](juice-shop/03-improper-input-validation/zero-stars/writeup.md) |
| ⭐ | Mass Dispel | Unhandled Client-Side Issues | UI / Skrót Shift | [Czytaj write-up](juice-shop/04-unhandled-client-side-issues/mass-dispel/writeup.md) |
| ⭐ | Exposed Metrics | Observability Failures | Rekonesans / /metrics | [Czytaj write-up](juice-shop/07-observability-failures/exposed-metrics/writeup.md) |
| ⭐ | Outdated Allowlist | Unvalidated Redirects | URL Manipulation | [Czytaj write-up](juice-shop/08-unvalidated-redirects/outdated-allowlist/writeup.md) |
| ⭐ | Web3 Sandbox | Broken Access Control | DevTools / Routing | [Czytaj write-up](juice-shop/05-broken-access-control/web3-sandbox/writeup.md) |
| ⭐⭐ | Empty User Registration | Improper Input Validation | Burp Suite Proxy | [Czytaj write-up](juice-shop/03-improper-input-validation/empty-user-registration/writeup.md) |
| ⭐⭐ | View Basket | Broken Access Control (IDOR) | Burp Suite Proxy | [Czytaj write-up](juice-shop/05-broken-access-control/view-basket/writeup.md) |
| ⭐⭐ | Security Policy | Miscellaneous | Rekonesans / sitemap | [Czytaj write-up](juice-shop/06-miscellaneous/security-policy/writeup.md) |

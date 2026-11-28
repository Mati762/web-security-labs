# Write-up: Exposed Metrics (OWASP Juice Shop ⭐)

* **Platforma:** OWASP Juice Shop (Docker localhost)
* **Kategoria:** Observability Failures / Exposure of Sensitive System Information
* **CWE:** CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor)
* **Status:** Rozwiązane (Recon / Domyślna ścieżka monitoringu)

---

### 1. Opis problemu
Aplikacja udostępnia publicznie bez żadnej autoryzacji punkt końcowy metryk systemowych przeznaczonych dla systemu monitorowania Prometheus. Odsłonięcie tego punktu pozwala atakującym na zbieranie informacji o obciążeniu serwera, wykorzystaniu pamięci, ruchu sieciowym oraz strukturze wewnętrznej aplikacji.

---

### 2. Kroki do odtworzenia (Proof of Concept)
1. W pasek adresu przeglądarki wpisano domyślną ścieżkę systemu Prometheus: `http://localhost:3000/metrics`.
2. Serwer zwrócił surowe metryki wydajnościowe oraz statystyki zapytań HTTP.
3. Wyświetlenie zasobu wywołało zdarzenie zaliczenia wyzwania.

---

### 3. Wpływ na bezpieczeństwo (Impact)
Publicznie dostępny endpoint `/metrics` ułatwia rekonesans (Reconnaissance). Atakujący może przeanalizować wzorce ruchu, wykryć ukryte endpointy zapytane przez użytkowników oraz zidentyfikować momenty przeciążenia serwera do przeprowadzenia skutecznego ataku DoS.

---

### 4. Proponowana naprawa
1. **Ograniczenie dostępu (Network Isolation):** Endpoint `/metrics` powinien być dostępny wyłącznie z sieci wewnętrznej (localhost lub sieć prywatna serwera monitorującego) i zablokowany dla ruchu z zewnętrznego Internetu na poziomie reverse proxy (Nginx/HAProxy).
2. **Autoryzacja:** Wymaganie tokena lub autoryzacji HTTP Basic Auth przy próbie odczytu metryk.

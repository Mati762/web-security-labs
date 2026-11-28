# Write-up: Outdated Allowlist (OWASP Juice Shop ⭐)

* **Platforma:** OWASP Juice Shop (Docker localhost)
* **Kategoria:** Unvalidated Redirects / Open Redirect
* **CWE:** CWE-601 (URL Redirection to Untrusted Site)
* **Status:** Rozwiązane (Recon / Modyfikacja URL)

---

### 1. Opis problemu
Aplikacja zawiera endpoint odpowiedzialny za przekierowywanie użytkowników na zewnętrzne strony internetowe (`/redirect?to=...`). Mechanizm weryfikacji adresów docelowych opiera się na białej liście (allowlist), która zawiera nieaktualne, wycofane z użytku adresy URL (w tym przypadku nieużywany już adres eksploratora bloków kryptowaluty DASH).

---

### 2. Kroki do odtworzenia (Proof of Concept)
1. Zidentyfikowano endpoint odpowiedzialny za przekierowania zewnętrznych linków (`/redirect`).
2. Przeanalizowano dopuszczalne cele przekierowań w kodzie frontendowym aplikacji.
3. Wklejono w pasek adresu przeglądarki wycofany ze stopki interfejsu adres docelowy:
   `http://localhost:3000/redirect?to=https://explorer.dash.org/address/XapA292BC9gPbrQjYgWJuFuXMfZ2AXLW2x`
4. Serwer pomyślnie przetworzył przekierowanie, co zaliczyło wyzwanie.

---

### 3. Wpływ na bezpieczeństwo (Impact)
Podatność typu Unvalidated Redirect (Open Redirect) umożliwia atakującym wykorzystanie zaufanej domeny serwera do prowadzenia kampanii phishingowych. Użytkownik, widząc bezpieczny początek adresu URL, może zostać nieświadomie przekierowany na złośliwą zewnętrzną stronę.

---

### 4. Proponowana naprawa
1. **Przegląd i czyszczenie allowlisty:** Regularne usuwanie nieużywanych i nieaktualnych domen zewnętrznych z listy dozwolonych celów przekierowań.
2. **Przekierowywania względne:** Stosowanie wyłącznie przekierowań wewnątrz-domenowych (ścieżki względne, np. `/profile`) zamiast przyjmowania pełnych adresów URL z protokołem `http://` / `https://`.

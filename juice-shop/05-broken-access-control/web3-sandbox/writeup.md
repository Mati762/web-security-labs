# Write-up: Web3 Sandbox (OWASP Juice Shop ⭐)

* **Platforma:** OWASP Juice Shop (Docker localhost)
* **Kategoria:** Broken Access Control / Unlinked Interface
* **CWE:** CWE-425 (Direct Request / Improper Access Control)
* **Status:** Rozwiązane (Recon / Analiza kodu JS)

---

### 1. Opis problemu
Aplikacja posiada ukrytą podstronę przeznaczoną do testowania kontraktów Web3/Ethereum, która nie została podlinkowana w nawigacji interfejsu użytkownika, ale jej trasa routingowa pozostała dostępna w kodzie źródłowym.

---

### 2. Kroki do odtworzenia (Proof of Concept)
1. Otwaro DevTools (`F12`) i przeanalizowano pliki skryptów frontendowych (`main.js`).
2. Przeprowadzono wyszukiwanie słów kluczowych `web3` oraz `sandbox` w sekcji routingu.
3. Odnaleziono zdefiniowaną trasę `web3-sandbox`.
4. Wpisano w pasek adresu przeglądarki URL: `http://localhost:3000/#/web3-sandbox`, co wywołało zaliczenie wyzwania.

---

### 3. Wpływ na bezpieczeństwo (Impact)
Pozostawienie ukrytych paneli testowych lub nieużywanych modułów w kodzie produkcyjnym powiększa powierzchnię ataku (Attack Surface) i może prowadzić do nieautoryzowanego dostępu do funkcji deweloperskich.

---

### 4. Proponowana naprawa
1. Usunięcie nieużywanych tras i komponentów testowych przed wdrożeniem aplikacji na środowisko produkcyjne.

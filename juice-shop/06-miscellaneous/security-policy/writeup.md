# Write-up: Security Policy (OWASP Juice Shop ⭐⭐)

* **Platforma:** OWASP Juice Shop (Docker localhost)
* **Kategoria:** Miscellaneous / Security Policy
* **CWE:** CWE-200 (Exposure of Sensitive Information to an Unauthorized Actor)
* **Status:** Rozwiązane (Recon / Odwiedzenie pliku security.txt)

---

### 1. Opis problemu
Wizytówka i dokumentacja konfiguracji bezpieczeństwa serwera zawiera standardowy plik `security.txt` (określony w standardzie RFC 9116) lub odnośniki w pliku `sitemap.xml`. Plik ten definiuje zasady zgłaszania podatności (Vulnerability Disclosure Policy) oraz dane kontaktowe do zespołu bezpieczeństwa.

---

### 2. Kroki do odtworzenia (Proof of Concept)
1. Podczas przeprowadzania wstępnego rekonesansu aplikacji wpisano w pasek adresu ścieżkę do mapy witryny: `http://localhost:3000/sitemap.xml`.
2. Aplikacja przekierowała żądanie lub udostępniła plik/ścieżkę dotyczącą polityki bezpieczeństwa (`/.well-known/security.txt`).
3. Odwiedzenie tego adresu zasobu wywołało zdarzenie zaliczenia wyzwania w aplikacji.

---

### 3. Wpływ na bezpieczeństwo (Impact)
Prawidłowo skonfigurowany plik `security.txt` nie stanowi podatności – jest to dobra praktyka pozwalająca badaczom bezpieczeństwa na bezpieczne i legalne zgłaszanie wykrytych błędów bezpośrednio do właścicieli systemu.

---

### 4. Proponowana naprawa
1. Wyzwanie pełni rolę edukacyjną. W środowiskach produkcyjnych zaleca się utrzymywanie aktualnego pliku `/.well-known/security.txt` z podaniem klucza PGP oraz oficjalnego kanału kontaktowego do zgłoszeń błędów.

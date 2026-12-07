# Write-up: Outdated Allowlist (OWASP Juice Shop ⭐)
- **Platforma:** OWASP Juice Shop (Docker localhost)
- **Kategoria:** Unvalidated Redirects
- **CWE:** CWE-601 (URL Redirection to Untrusted Site)
- **Status:** Rozwiązane (Manualnie / Burp Suite)

## 1. Opis problemu

To wyzwanie, nazwane „Outdated Allowlist”, polega na wykorzystaniu niesprawdzonych przekierowań i nieaktualnej listy dozwolonych adresów w mechanizmie przekierowań aplikacji internetowej. Zadanie polega na manipulowaniu adresem URL w celu przekierowania na niezatwierdzony lub niezamierzony adres kryptowaluty poprzez wykorzystanie luk na liście dozwolonych.

## 2. Kroki do odtworzenia (Proof of Concept)

1. Przeanalizowano kod źródłowy front-entu w przeglądarce (DevTools / F12), wyciągając nieaktualny adres kryptowalutowy powiązany z projektem:

```javascript
showBitcoinQrCode() {
    this.dialog.open(Js, {
        data: {
            data: `bitcoin:1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`,
            url: `./redirect?to=[https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm](https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm)`,
            address: `1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm`,
            title: `TITLE_BITCOIN_ADDRESS`
        }
    })
}
```

```javascript
showEtherQrCode() {
    this.dialog.open(Js, {
        data: {
            data: `0x0f933ab9fCAAA782D0279C300D73750e1311EAE6`,
            url: `./redirect?to=[https://etherscan.io/address/0x0f933ab9fcaaa782d0279c300d73750e1311eae6](https://etherscan.io/address/0x0f933ab9fcaaa782d0279c300d73750e1311eae6)`,
            address: `0x0f933ab9fCAAA782D0279C300D73750e1311EAE6`,
            title: `TITLE_ETHER_ADDRESS`
        }
    })
}
```

2. Przechwycono w Burp Suite zapytanie przekierowujące do domeny zewnętrznej:

```http
GET /redirect?to=[https://github.com/juice-shop/juice-shop](https://github.com/juice-shop/juice-shop) HTTP/1.1
Host: localhost:3000
```

3. Przesłano żądanie do narzędzia Burp Intruder i podmieniono wartość parametru to= na odnaleziony adres kryptowalutowy:

```http
GET /redirect?to=[https://blockchain.info/address/1F1tAaz5x1HUXrCNLbtMDqcw6o5GNn4xqX](https://blockchain.info/address/1F1tAaz5x1HUXrCNLbtMDqcw6o5GNn4xqX) HTTP/1.1
Host: localhost:3000
```

4. W zakładce Payloads wyłączono automatyczne kodowanie znaków (URL-encode these characters).
5. Po wysłaniu zapytania serwer zwrócił odpowiedź ze statusem 302 Found, pomyślnie rozwiązując wyzwanie.

## 3. Wpływ na bezpieczeństwo (Impact)

Możliwość wykorzystania zaufanej domeny serwisu do przekierowywania użytkowników na zewnętrzne strony pozwala atakującemu na:

- Przeprowadzenie skutecznych ataków phishingowych (użytkownik ufa domenie początkowej w linku).
- Ominięcie filtrów bezpieczeństwa opartych na zaufanych domenach w wiadomościach e-mail lub wiadomościach prywatnych.

## 4. Proponowana naprawa

1. Usunięcie nieaktualnych i nieużywanych wpisów z backendowej listy dozwolonych domen (allowlist).
2. Stosowanie ścisłej walidacji przekierowań opartej na relatywnych ścieżkach (np. /profile) zamiast przyjmowania pełnych zewnętrznych adresów URL.

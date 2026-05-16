# Osobista Strona-Wizytówka

To jest kod źródłowy mojej osobistej strony internetowej, dostępnej pod adresem [maciejskulski.omg.lol](https://maciejskulski.omg.lol).

## Filozofia Projektu

Stronę zaprojektowałem zgodnie z kilkoma zasadami, które są dla mnie ważne w technologii i cyberbezpieczeństwie. Kod źródłowy pozostaje w pełni otwarty do wglądu.

* **🛡️ Security-First**
    * Restrykcyjna polityka `Content Security Policy (CSP)` pomaga ograniczać ryzyko ataków XSS.
    * Zastosowano dodatkowe zabezpieczenia, takie jak `Permissions-Policy` i `Referrer-Policy`.
    * Wszystkie linki otwierane w nowej karcie posiadają `rel="noopener noreferrer"`.

* **⚡ Minimalizm zamiast frameworków**
    * Całość działa jako pojedynczy plik `index.html`.
    * Strona nie korzysta z frameworków ani zbędnych bibliotek JavaScript.
    * Mniej zależności oznacza większą niezawodność, prostotę i lepszą wydajność.

* **🌐 Dwujęzyczność (PL / EN)**
    * Strona dostępna jest w języku polskim i angielskim.
    * Przełącznik języka działa bez przeładowania strony.
    * Obsługiwany jest parametr URL `?lang=en`.

* **🕰️ Warszawa Time**
    * Strona wyświetla aktualny czas dla strefy `Europe/Warsaw`.
    * Zegar synchronizuje się z początkiem każdej minuty.

* **♿ Accessibility**
    * Struktura oparta jest na semantycznym HTML5.
    * Zaimplementowano `ARIA` oraz style dla `:focus-visible`.
    * Layout pozostaje responsywny na urządzeniach mobilnych i desktopowych.

* **🕵️ Privacy-Focused**
    * Strona nie korzysta z cookies, trackerów ani narzędzi analitycznych.
    * Minimum zbierania danych. Maksimum prywatności.

---

Osoby, które lubią zaglądać do kodu źródłowego, prawdopodobnie znajdą tam kilka dodatkowych smaczków 👀🙂

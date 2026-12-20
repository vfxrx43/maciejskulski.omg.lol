# Maciej Skulski — osobista strona internetowa

Kod źródłowy mojej osobistej wizytówki internetowej dostępnej pod adresem [maciejskulski.omg.lol](https://maciejskulski.omg.lol).

Stronę zaprojektowałem z myślą o prostocie, bezpieczeństwie, prywatności i ograniczeniu zależności od zewnętrznych usług. Zależało mi również na zachowaniu pełnej kontroli nad kodem oraz możliwości jego samodzielnego utrzymania.

## Architektura

Całość została zamknięta w jednym pliku `index.html`, zawierającym HTML, CSS i JavaScript.

- Semantyczny HTML5.
- Natywny JavaScript (Vanilla JS).
- CSS bez zewnętrznych frameworków.
- Systemowe kroje pisma.
- Brak zewnętrznych bibliotek JavaScript.
- Brak procesu kompilacji i zależności od menedżerów pakietów.

Strona jest utrzymywana w ramach usługi [omg.lol](https://omg.lol) i publikowana bezpośrednio za pomocą dostępnego tam edytora HTML. Repozytorium GitHub służy do udostępniania kodu źródłowego i przechowywania historii jego zmian.

## Bezpieczeństwo

W kodzie zastosowałem mechanizmy ograniczające możliwość wykonywania nieautoryzowanych skryptów oraz ładowania niepożądanych zasobów.

- Content Security Policy (CSP) z wykorzystaniem skrótów SHA-256 dla osadzonych skryptów i stylów.
- Brak dyrektyw `unsafe-inline` oraz `unsafe-eval`.
- Ograniczenie połączeń inicjowanych przez skrypty za pomocą `connect-src 'self'`.
- Wyłączenie obsługi obiektów osadzonych poprzez `object-src 'none'`.
- Zablokowanie wysyłania formularzy poprzez `form-action 'none'`.
- Polityka odsyłaczy `strict-origin-when-cross-origin`.
- Zastosowanie `noopener` i `noreferrer` dla odnośników otwieranych w nowych kartach.
- Walidacja obsługiwanych wartości parametru językowego.

Zmiana zawartości chronionych bloków `<script>` lub `<style>` wymaga ponownego obliczenia odpowiadających im skrótów SHA-256 oraz aktualizacji polityki CSP.

Konfiguracja serwera i nagłówków odpowiedzi HTTP pozostaje po stronie dostawcy hostingu.

## Dwujęzyczność

Strona jest dostępna w dwóch wersjach językowych.

- [Polski](https://maciejskulski.omg.lol/) — język domyślny.
- [English](https://maciejskulski.omg.lol/?lang=en) — wersja angielska.

Przełączanie języka odbywa się bez przeładowania strony. Mechanizm wykorzystuje parametr URL `?lang=en`, History API oraz dynamiczną aktualizację atrybutu `lang` dokumentu HTML.

Wybór języka nie wymaga zapisywania cookies ani korzystania z Local Storage.

## Automatyczna aktualizacja informacji

Wybrane elementy strony aktualizują się automatycznie na podstawie bieżącej daty urządzenia użytkownika.

- Staż zawodowy obliczany od 2002 roku.
- Rok kalendarzowy w stopce.
- Aktualny czas lokalny w Polsce.

Mechanizm działa w obu wersjach językowych.

## Czas lokalny — Europe/Warsaw

Zegar wyświetla aktualny czas w Tychach niezależnie od strefy czasowej odwiedzającego.

Podstawowy mechanizm wykorzystuje `Intl.DateTimeFormat` oraz strefę `Europe/Warsaw`.

Dodatkowo zaimplementowałem zapasowy algorytm obliczający czas środkowoeuropejski (CET) i czas środkowoeuropejski letni (CEST) zgodnie z obecnymi europejskimi zasadami zmiany czasu.

- Automatyczne uwzględnianie czasu letniego i zimowego.
- Synchronizacja aktualizacji zegara z początkiem kolejnej minuty.
- Odświeżanie czasu po ponownym wyświetleniu karty przeglądarki.
- Brak zależności od zewnętrznych serwisów czasu.

## Dostępność i responsywność

- Semantyczna struktura dokumentu HTML.
- Obsługa nawigacji za pomocą klawiatury.
- Atrybuty ARIA informujące o aktualnym wyborze języka.
- Style `:focus-visible` dla elementów interaktywnych.
- Obsługa preferencji `prefers-reduced-motion`.
- Responsywny układ wykorzystujący Flexbox, Media Queries i funkcję `clamp()`.
- Uwzględnienie bezpiecznych obszarów ekranu urządzeń mobilnych (`safe-area-inset`).

## Metadane i dane strukturalne

Strona zawiera metadane wspierające indeksowanie treści oraz generowanie podglądów podczas udostępniania adresu.

- HTML Meta Tags.
- Canonical URL.
- Open Graph.
- Twitter Cards.
- Schema.org w formacie JSON-LD z wykorzystaniem typu `Person`.
- Właściwości `sameAs` oraz `knowsAbout`.

W metadanych opisujących doświadczenie zawodowe zastosowałem rok rozpoczęcia kariery, aby zachować aktualność informacji niezależnie od obsługi JavaScript przez roboty indeksujące.

## Prywatność

Kod strony nie implementuje mechanizmów śledzenia użytkowników.

- Brak własnych plików cookies.
- Brak narzędzi analitycznych i reklamowych.
- Brak fingerprintingu.
- Brak zapisywania danych w Local Storage i Session Storage.
- Brak zewnętrznych usług dostarczających fonty.
- Brak formularzy zbierających dane osobowe.

Zasady przetwarzania danych na poziomie infrastruktury hostingowej określa dostawca usługi omg.lol.

## Uruchomienie lokalne

Strona nie wymaga instalacji dodatkowego oprogramowania, pobierania zależności ani kompilacji.

Wystarczy pobrać plik `index.html` i otworzyć go w przeglądarce internetowej. Wyświetlenie zdjęcia profilowego wymaga połączenia z Internetem.

## Autor

[Maciej Skulski](https://maciejskulski.omg.lol)

[LinkedIn](https://www.linkedin.com/in/maciej-skulski/) · [GitHub](https://github.com/vfxrx43)

Tychy, Polska

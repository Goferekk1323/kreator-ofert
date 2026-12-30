# Kreator ofert

Prywatna aplikacja na Windows do przygotowywania szkiców własnych ofert na Allegro. Nie jest udostępniana innym firmom.

## Co robi
- Wyszukuje produkt w Katalogu Allegro po kodzie EAN.
- Pobiera kategorie i parametry potrzebne do wystawienia oferty.
- Wysyła zdjęcia i zapisuje nieaktywny szkic. Ofertę publikuje ręcznie sprzedawca.

## Połączenie z Allegro
OAuth 2.0 (device flow), uprawnienia:
- `allegro:api:sale:offers:read` – katalog, kategorie i własne szkice
- `allegro:api:sale:offers:write` – wysyłanie zdjęć i zapis szkiców
- `allegro:api:sale:settings:read` – lista producentów (GPSR)

## Dane i bezpieczeństwo
- Aplikacja nie pobiera zamówień, wiadomości ani danych kupujących.
- Klucze są zaszyfrowane na komputerze sprzedawcy.
- Nazwa, dane i zdjęcia produktu są przetwarzane przez usługi OpenAI.

## Kontakt
firmavvmarket@gmail.com

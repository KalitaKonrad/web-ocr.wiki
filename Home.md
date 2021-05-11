## Założenia projektu

Aplikacja ma umożliwiać wykorzystanie Google OCR API do analizy tekstów (plików PDF). Wyświetlane będą właściwości tekstu oraz będzie możliwość jego edycji już po sparsowaniu poprzez API.

## Frontend
- React
- TypeScript
- ChakraUI
- Axios (biblioteka do wysyłania zapytań i komunikacji z backendem)
- Next JS (połączenie z Google Vision Api i Cloud Storage)

Wstępny design:

![design](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/09f4719d-3352-4de9-8bf6-a11525e99cd1/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20210414%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20210414T081119Z&X-Amz-Expires=86400&X-Amz-Signature=304218a8e51c559208c5e6716bb482edf8d98dd31e97bf376687790da66f6ce0&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)

Otrzymywany response zawiera wykryty tekst oraz jego koordynaty. W przypadku detekcji w pliku pdf/tiff dodatkowo otrzymujemy lokacje w pliku pdf i daną stronę.

## Wybrana metodyka

**Klasyczna** - wybraliśmy ją ze względu na to, że pozwala na dokładne zaplanowanie poszczególynch prac oraz bezwzględne trzymanie się terminów. Projekt będzie realizowany krok po kroku, bez jakichkolwiek zmian, ponieważ jest to dość wąska tematyka to nie przewidujemy żadnych większych zmian.


## Licencja

W projekcie użyta będzie licencja **GPL-3.0 License**.



# Realizacja Projektu podzielona na etapy
1. Zaprojektowanie i implementacja głównego szkieletu strony
2. Połączenie z Google Api, konfiguracja, autoryzacja, przetworzenie testowych zapytań i odpowiedzi
3. Detekcja tekstu na podstawie wysyłanego zapytania do Google Api wraz z nazwą pliku wprowadzoną przez użytkownika w aplikacji. Wyświetlanie detekcji. (ten etap zakłada, że plik został uprzednio umieszczony w zasobniku Cloud Storage)
4. Ładowanie pliku z lokalnego zasobu i jego podgląd w aplikacji.
5. Przesyłanie plików do zasobnika w Cloud Storage bezpośrednio z aplikacji
6. Podgląd i nawigacja między stronami w panelu bocznym. Obsługa detekcji pozostałych stron pliku.
7. Zapisywanie detekcji i przesłanego pliku po przeładowaniu strony
8. Wyświetlanie właściwości wykrytego tekstu.
9. Obsługa błędów
10. Końcowe stylowanie
11. Konfiguracja Vercel do deploymentu
12. Testowanie i naprawa błędów

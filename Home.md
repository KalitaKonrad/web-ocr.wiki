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



## Realizacja Projektu podzielona na etapy
1. Zaprojektowanie i implementacja głównego szkieletu strony
2. Połączenie z Google Api, konfiguracja, autoryzacja, przetworzenie testowych zapytań i odpowiedzi
3. Detekcja tekstu na podstawie wysyłanego zapytania do Google Api wraz z nazwą pliku wprowadzoną przez użytkownika w aplikacji. Wyświetlanie detekcji. (ten etap zakłada, że plik został uprzednio umieszczony w zasobniku Cloud Storage)
4. Ładowanie pliku z lokalnego zasobu i jego podgląd w aplikacji.
5. Przesyłanie plików do zasobnika w Cloud Storage bezpośrednio z aplikacji
6. Podgląd i nawigacja między stronami w panelu bocznym. Obsługa detekcji pozostałych stron pliku.
7. Zapisywanie detekcji po zmienieniu strony
8. Wyświetlanie właściwości wykrytego tekstu.
9. Obsługa błędów
10. Końcowe stylowanie
11. Konfiguracja Vercel do deploymentu
12. Testowanie i naprawa błędów

## Podział na komponenty

1. **Main Content:**
* W głównym oknie znajdują się dwa komponenty główne - _TextArea_. Znajdują się one na środku widoku. Komponent po lewej stronie umożliwia podgląd (odpowiednio duże okno, tak aby było czytelne) obecnie wybranej strony PDFa. Na dole tego komponentu znajdują się przyciski do nawigacji pomiędzy stronami. Wszystkie zmiany stron są zsynchronizowane z widokiem znajdującym się w panelu bocznym po lewej stronie (opis tego komponentu poniżej). Drugi komponent typu _TextArea_ znajdujący się po prawej stronie daje wynikowy tekst po przepuszczeniu go poprzez Google OCR API. Zwrócony tekst jest w pełni edytowalny - użytkownik może w niego ingerować, a jego akcje zapisywane są w stanie aplikacji.
2. **Left Panel:**
* Panel boczny znajdujący się po lewej stronie umożliwia podgląd załadowanego lokalnie pliku PDF. Zawiera on listę komponentów _SiteThumbnail_, które reprezentują poszczególne strony PDFa. Możemy tam swobodnie poruszać się po wszystkich stronach i przełączać między nimi. Widoczne tam strony PDFa nie mają żadnych zmian i są czystym plikiem wczytanym przez użytkownika. Do poprawnego wyświetlenia PDFa użyta została biblioteka _react-pdf_.
3. **Right Panel:**
* Panel boczny znajdujący się po prawej stronie prezentuje właściwości wykrytego przy użyciu Google OCR API tekstu.
4. **Upload File Modal:**
* Komponent odpowiedzialny za umożliwienie wrzucenie pliku lokalnie od użytkownika i przesłanie go na backend (NextJS). Komponent ten używa biblioteki _react-dropzone_, która poza zwykłym wybraniem pliku z systemu plików umożliwia funkcjonalność _drag'n'drop_. Wybierany plik jest walidowany i w przypadku, gdy jego rozszerzenie różni się od _.pdf_ to stosowna informacja zwortna wyświetlana jest użytkownikowi.
* Jeśli plik zostanie zaakceptowany (ma rozszerzenie PDF) to jest on przesyłany na backend gdzie plik jest przesyłany dalej do Google Cloud Storage. Przechowywanie tam pliku jest wymagan, poniewaz tylko stamtąd Google OCR API jest w stanie wykonać detekcję. Po zapisaniu tego pliku wysyłane jest zapytanie, aby została wykonana detekcja tekstu. Jako rezultat odsyłany jest JSON z wykrytym tekstem i jego parametrami.
5. **Store:**
* mechanizm state-management z wykorzystaniem pakietu zustand. Store
przechowuje wykrytą detekcje w tablicy tesktów dla każdej strony pliku. Po
modyfikacji detekcji przez użytkownika elementy tablicy są modyfikowane.
Dzięki takiemu przechowywaniu tekstów można się do nich łatwo odwołać
w całej aplikacji oraz zachować zmodyfikowany tekst użytkownika przez
cały czas jego użytkowania aplikacji
6. **API:**
* API umożliwia komunikacje z Cloud Storage oraz Google Vision Api.
Frontend do komunikacji z API wykorzystuje pośrednio bibliotekę axios.
* Upload plików do zdefiniowanego zasobnika Cloud Storage wykorzystując
metodę POST. Przesyłany plik jest wcześniej wprowadzony przez
użytkownika
* Wysyłanie requestów do Google Vision Api o detekcje tekstu na podstawie
nazwy do wcześniej zapisanego w zasobniku Cloud Storage pliku PDF.
Otrzymywanie odpowiedzi w formacie JSON zawierającej detekcje wraz z
dodatkowymi właściwościami.




Do stylowania każdego z powyższych komponentów została użyta ChakraUI. Do dbania o poprawność typowania i czysty kod zostały użyte odpowiednio TypeScript + Eslint. 
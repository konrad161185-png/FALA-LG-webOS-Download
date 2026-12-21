# FALA · Radio i podcasty na LG webOS

Słuchaj radia i podcastów na telewizorze LG. Wybierz jedną z 18 stacji lub znajdź kolejne w katalogu Radio Browser. Pilotem zmienisz stację, powiększysz wizualizację i przełączysz motyw.

**[Pobierz FALA 0.18.0 na LG webOS · IPK](https://github.com/konrad161185-png/FALA-LG-webOS-Download/releases/download/v0.18.0/pl.fala.radio_0.18.0_all.ipk)**  ·  [Instrukcja instalacji](#instalacja)  ·  [Wydanie 0.18.0](https://github.com/konrad161185-png/FALA-LG-webOS-Download/releases/tag/v0.18.0)

![Ekran radia w motywie klasycznym](images/klasyczny.jpg)

## Zmiany od wersji 0.16.0

### 0.18.0 · Kolory EQ z okładki

Otwórz **FALA → Wygląd → Kolorystyka EQ**. Każde naciśnięcie **OK** przełącza tryb.

- **Automatyczna** jest domyślna. FALA dobiera barwy słupków do okładki utworu. Przejście między paletami trwa dwie sekundy. Gdy brakuje okładki lub nie można odczytać jej kolorów, wraca klasyczna kolorystyka.
- **Jednolita** dodaje wiersz **Kolor**. Naciśnij **OK**, aby wybrać turkus, błękit, fiolet, róż, czerwień, złoto, zieleń lub biel.
- **Klasyczna** zachowuje dotychczasowe kolory wybranego stylu EQ.

Wybór jest zapisywany na telewizorze. Kolorystyka działa w motywie klasycznym i świątecznym, także na pełnym ekranie. Lampki zachowują własne barwy.

### 0.17.0 · Dynamika i duży EQ

- **Dynamika EQ** pozwala wybrać spokojniejsze ruchy słupków, domyślną dynamikę naturalną lub szybką reakcję znaną z wcześniejszych wersji. Ustawienie nie zmienia reakcji lampek na muzykę.
- **Duży EQ po bezczynności** może powiększyć wykres po 30 sekundach albo po 1, 2, 5 lub 10 minutach słuchania radia. Domyślnie funkcja jest wyłączona. Nie przerywa korzystania z menu ani podcastów. Naciśnij **OK**, aby wrócić do listy stacji.

Na LG 55QNED87T6B sprawdzono trzy tryby kolorystyczne w obu motywach, zmianę palety podczas odtwarzania i zapis wyboru. Przy symulowanym braku okładki EQ wrócił do klasycznych barw.

## Wersje 0.12–0.16

### 0.16.0 · Podcasty

Wybierz **FALA → Podcasty**, wpisz nazwę audycji i naciśnij **Szukaj**. Otwórz wynik i wybierz **＋ Dodaj**. Zapisane audycje znajdziesz w **Moich podcastach**, skąd możesz je również usunąć.

- Każdy podcast ma trzy listy z licznikami – **Wszystkie**, **Rozpoczęte** i **Odsłuchane**. Najnowsze odcinki są na górze, a te bez daty na końcu.
- FALA zapamiętuje na telewizorze miejsce przerwania każdego odcinka. Po zakończeniu nagrania możesz odtworzyć je od początku.
- Pilotem możesz wstrzymać i wznowić nagranie, cofnąć je o 15 sekund lub przewinąć o 30 sekund. Na liście odcinków strzałka w prawo prowadzi do sterowania odtwarzaniem.
- Radio może grać podczas przeglądania katalogu. Po rozpoczęciu podcastu radio się zatrzymuje. Przycisk **Wróć do radia** przywraca wcześniej odtwarzaną stację. Wyłącznik czasowy działa też przy podcastach.

Wyszukiwanie korzysta z polskiego katalogu Apple. Lista nagrań zależy od kanału RSS wydawcy. Na LG 55QNED87T6B sprawdzono kolejność 424 odcinków jednego podcastu oraz odtwarzanie przykładowego nagrania, pauzę, przewijanie, wznowienie po ponownej instalacji i oznaczenie odcinka jako odsłuchanego.

### 0.15.0 · EQ i lampki

Poprawiono przekazywanie próbek dźwięku do analizatora i synchronizację z odtwarzaniem MP3 i AAC. Przywrócono ruch wykresu EQ i miganie lampek na choince. Z logo usunięto trzy poziome kreski. Przycisk **FALA** nadal otwiera menu.

### 0.14.0 · Menu i ustawienia

- W obu motywach przycisk **FALA** w lewym górnym rogu otwiera menu. Z wykresu EQ naciśnij **↑**, a potem **OK**. Przycisk **Wstecz** cofa o jeden poziom.
- Menu daje dostęp do stacji, wyszukiwarki, pogody, motywów, stylów EQ, pełnego ekranu i wyjścia z aplikacji.
- Możesz włączyć automatyczne odtwarzanie radia i pełny ekran przy starcie.
- Wyłącznik czasowy zatrzymuje odtwarzanie po 15, 30, 60 lub 90 minutach. Telewizor pozostaje włączony.
- Ekran **O aplikacji** zawiera wersję, dane autora, adres kontaktowy i kod QR do strony pobierania. **Aktualizacje** sprawdzają najnowsze wydanie na GitHubie. Instalacja pozostaje ręczna.

### 0.13.0 · Dokładniejszy wybór miejscowości

Wyniki pogody pokazują kraj, powiat, gminę i województwo, jeśli te dane są dostępne. Po przecinku możesz wpisać powiat lub gminę, np. **Nowa Wieś, Kęty**. Filtr działa także bez polskich znaków.

### 0.12.0 · Wizualizacja dźwięku

Wszystkie trzy style EQ pokazują 50 pasm obliczanych z dźwięku MP3 lub AAC. Lampki choinkowe reagują na niskie częstotliwości. Kiedy brakuje próbek, wykres opada. Na telewizorach bez obsługi MediaSource wizualizacja może być niedostępna.

## Logotypy stacji

Stacje dodane z wyszukiwarki mają własne logotypy. FALA pobiera je z katalogu lub ze strony nadawcy, także dla wcześniej zapisanych stacji. Gdy nie znajdzie grafiki, wyświetli inicjały. Tytuły, wykonawcy i okładki zależą od danych dostępnych u nadawcy i w serwisach muzycznych.

## Obsługa pilotem

| Chcę… | Co nacisnąć |
|---|---|
| Słuchać stacji | Wybierz kafelek strzałkami i naciśnij **OK**. |
| Dodać stację | Z pierwszego rzędu przejdź w górę do **Dodaj stację**. Wpisz przynajmniej dwa znaki i zatwierdź wynik. |
| Usunąć własną stację | Otwórz **Dodaj stację** z pustym polem, wybierz stację i potwierdź usunięcie. |
| Powiększyć wizualizację | Wybierz wykres i naciśnij **OK**. Strzałki w lewo i prawo przełączają stacje. Ponowne **OK** przywraca listę. |
| Zmienić wygląd | **Styl EQ** przełącza trzy wizualizacje. **Motyw** przełącza tło klasyczne i świąteczne. |
| Wyświetlić pogodę | Wybierz miejscowość w ustawieniach pogody. Temperatura i opis odświeżają się co 5 minut. |

![Wyszukiwanie i dodawanie nowych stacji](images/wyszukiwanie.jpg)

## Motyw świąteczny

Podczas słuchania radia na tle zimowego krajobrazu pada śnieg. Lampki reagują na bas, gdy telewizor udostępnia aplikacji próbki dźwięku. Animowane tło pomaga utrzymać widoczność odtwarzacza. W trybie awaryjnym bez wideo może pojawić się wygaszacz.

![Motyw świąteczny z choinką](images/swieta.jpg)

Zrzuty pokazują aplikację 0.9.0 uruchomioną w Edge w środowisku testowym. Wygląd na telewizorze może się różnić.

## Instalacja

To wydanie testowe dla **LG webOS TV**. Do instalacji potrzebujesz komputera i aktywnej sesji Developer Mode. Użyj pliku **.ipk** z wydania. Automatyczne archiwa ZIP i TAR GitHuba zawierają tylko materiały tej strony.

1. Podłącz komputer i telewizor do tej samej sieci. Na komputerze zainstaluj [webOS CLI według instrukcji LG](https://webostv.developer.lge.com/develop/tools/cli-introduction).
2. Na telewizorze zainstaluj **Developer Mode** ze sklepu LG. Zaloguj się na konto LG Developer, włącz **Dev Mode Status** i pozwól telewizorowi się zrestartować.
3. Otwórz ponownie Developer Mode i sprawdź adres IP. Na komputerze uruchom poniższe polecenie. Wybierz **add**, nadaj urządzeniu nazwę **fala**, podaj adres IP telewizora, port **9922** i użytkownika **prisoner**. Zapisz urządzenie.

       ares-setup-device

4. Włącz **Key Server** w Developer Mode. Uruchom polecenie i wpisz kod parowania z telewizora. Nie udostępniaj kodu innym osobom.

       ares-novacom --device fala --getkey

5. Otwórz terminal w folderze z pobranym instalatorem. Zainstaluj i uruchom aplikację. Jeśli masz już sparowany telewizor, użyj jego nazwy zamiast fala.

       ares-install -d fala pl.fala.radio_0.18.0_all.ipk
       ares-launch -d fala pl.fala.radio

**Sesja Developer Mode jest ograniczona czasowo.** Przed jej wygaśnięciem użyj **EXTEND** przy aktywnym połączeniu z internetem. [Instrukcja LG ze zdjęciami i opisem parowania](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app).

## Zgodność i dane

FALA obsługuje bezpośrednie strumienie MP3 i AAC. Pakiet 0.18.0 sprawdzono na LG 55QNED87T6B w obu motywach. Na innych modelach dostępność funkcji może się różnić.

Stacje, podcasty, postępy słuchania i ustawienia są zapisywane lokalnie. Aplikacja korzysta z serwerów nadawców, w tym przez HTTP. Nazwy stacji trafiają do Radio Browser, a zapytania o podcasty do Apple. Kanały RSS i nagrania są pobierane od wydawców. Informacje i grafiki pochodzą też ze stron nadawców, Online Radio Box, Deezer i iTunes. Przy wyszukiwaniu okładek tytuł i wykonawca mogą trafiać do serwisów muzycznych. Pogodę dostarcza [Open-Meteo](https://open-meteo.com/), a flagi FlagCDN.

## Wcześniejsze wydania

- **0.11.0** · Płynniejsze odtwarzanie po zmianie stacji i mniejsze obciążenie procesora.
- **0.10.0** · Buforowanie dźwięku i zachowanie animowanego tła przy ponownym łączeniu.
- **0.9.0** · Logotypy własnych stacji i uzupełnianie brakujących grafik.
- **0.8.0** · Katalog internetowy, dodawanie i usuwanie stacji.
- **0.7.0** · Wspólny odtwarzacz dźwięku i animowanego tła.
- **0.6.0** · Próby animowanego tła podczas odtwarzania.
- **0.5.0** · Ulepszone metadane utworów i audycji oraz wyszukiwanie okładek.

© Konrad Kowalczyk · FALA. Aplikacja do użytku osobistego. Autor nie udziela zgody na dalsze rozpowszechnianie aplikacji ani jej kodu. Nazwy, logo, okładki i transmisje należą do ich właścicieli.



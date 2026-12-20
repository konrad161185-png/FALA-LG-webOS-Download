# FALA · Radio na LG webOS

Słuchaj radia na telewizorze LG. Wybierz jedną z 18 stacji lub znajdź kolejne w katalogu Radio Browser. Pilotem zmienisz stację, powiększysz wizualizację i przełączysz motyw.

**[Pobierz FALA 0.11.0 na LG webOS · IPK](https://github.com/konrad161185-png/FALA-LG-webOS-Download/releases/download/v0.11.0/pl.fala.radio_0.11.0_all.ipk)**  ·  [Instrukcja instalacji](#instalacja)  ·  [Wydanie 0.11.0](https://github.com/konrad161185-png/FALA-LG-webOS-Download/releases/tag/v0.11.0)

![Ekran radia w motywie klasycznym](images/klasyczny.jpg)

## Co nowego w 0.11.0

- FALA przekazuje dźwięk do odtwarzacza przed analizą rytmu lampek. Większe porcje danych i zmiany w sposobie zabezpieczania kodu zmniejszają obciążenie procesora.
- Przed startem aplikacja gromadzi 4 sekundy dźwięku. Przy uzupełnianiu bufora i alternatywnej próbie połączenia czeka na 6 sekund zapasu. Uruchomienie stacji może przez to potrwać nieco dłużej.
- Animacja śniegu i lampek wymaga mniej pracy procesora. Aktywne tło nadal pomaga zapobiegać uruchomieniu wygaszacza podczas słuchania radia.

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

       ares-install -d fala pl.fala.radio_0.11.0_all.ipk
       ares-launch -d fala pl.fala.radio

**Sesja Developer Mode jest ograniczona czasowo.** Przed jej wygaśnięciem użyj **EXTEND** przy aktywnym połączeniu z internetem. [Instrukcja LG ze zdjęciami i opisem parowania](https://webostv.developer.lge.com/develop/getting-started/developer-mode-app).

## Zgodność i dane

FALA obsługuje bezpośrednie strumienie MP3 i AAC. Pakiet 0.11.0 sprawdzono na LG 55QNED87T6B po przełączeniu 20 stacji. Na innych modelach dostępność funkcji może się różnić.

Stacje i ustawienia są zapisywane lokalnie. Aplikacja korzysta z serwerów nadawców, w tym przez HTTP. Wyszukiwana nazwa trafia do Radio Browser. Informacje i grafiki pochodzą też ze stron nadawców, Online Radio Box, Deezer i iTunes. Przy wyszukiwaniu okładek tytuł i wykonawca mogą trafiać do serwisów muzycznych. Pogodę dostarcza [Open-Meteo](https://open-meteo.com/), a flagi FlagCDN.

## Historia wydań

- **0.11.0** · Płynniejsze odtwarzanie po zmianie stacji i mniejsze obciążenie procesora.
- **0.10.0** · Buforowanie dźwięku i zachowanie animowanego tła przy ponownym łączeniu.
- **0.9.0** · Logotypy własnych stacji i uzupełnianie brakujących grafik.
- **0.8.0** · Katalog internetowy, dodawanie i usuwanie stacji.
- **0.7.0** · Wspólny odtwarzacz dźwięku i animowanego tła.
- **0.6.0** · Próby animowanego tła podczas odtwarzania.
- **0.5.0** · Ulepszone metadane utworów i audycji oraz wyszukiwanie okładek.

© Konrad Kowalczyk · FALA. Aplikacja do użytku osobistego. Autor nie udziela zgody na dalsze rozpowszechnianie aplikacji ani jej kodu. Nazwy, logo, okładki i transmisje należą do ich właścicieli.

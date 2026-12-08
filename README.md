# Zdrowie w Twoim Mieście — React + Node.js + SQLite

Zdrowie w Twoim Mieście to responsywna aplikacja internetowa, której głównym celem jest ułatwienie użytkownikom wyszukiwania placówek medycznych, aptek oraz informacji o dostępności świadczeń zdrowotnych w ich okolicy. Aplikacja wykorzystuje ogólnodostępne dane publiczne udostępniane przez Narodowy Fundusz Zdrowia (NFZ), Centrum e-Zdrowia oraz Główny Urząd Statystyczny (GUS).

Główną funkcjonalnością aplikacji jest wyszukiwarka terminów wizyt lekarskich w ramach NFZ, która umożliwia znalezienie placówek oferujących wybrane świadczenia medyczne. Użytkownik określa miasto oraz interesującą go specjalizację, a aplikacja wyświetla listę placówek posortowaną według daty pierwszego wolnego terminu. Dzięki temu użytkownik może szybko porównać dostępne możliwości i wybrać placówkę oferującą najkrótszy czas oczekiwania.

Aplikacja udostępnia również interaktywną mapę, na której znajdują się lokalizacje przychodni, szpitali oraz aptek. Użytkownicy mogą korzystać z filtrów umożliwiających wyszukiwanie placówek według ich rodzaju, dostępności, godzin otwarcia, pełnionych dyżurów oraz dostępnych udogodnień, takich jak parking czy przystosowanie dla osób z niepełnosprawnościami.

## Uruchomienie

Wymagany Node.js 22+ i npm. W folderze projektu:

```powershell
npm install
npm run install:all
npm run dev
```

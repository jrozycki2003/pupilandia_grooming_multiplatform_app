# Raport: backend i API — Pupilandia

**Przedmiot:** Bezpieczeństwo Aplikacji i Systemów Mobilnych, zajęcia 8\
**Autorzy:** Michał Dyrka, Jakub Różycki, Mateusz Sarwa\
**Data:** 11.12.2026\
**Stack:** Flutter + Firebase Auth + Cloud Firestore + Cloud Storage. Nie ma własnego serwera: „endpointy” to kolekcje Firestore i ścieżki Storage wywoływane bezpośrednio przez SDK.\
**Metoda:** przegląd kodu `lib/`. W repo nie ma `firestore.rules` ani `storage.rules`, więc uprawnienia ustalamy z zapytań, które działają na koncie zwykłego klienta (Firestore odrzuca całe zapytanie, jeśli reguła nie dopuszcza wszystkich dokumentów).

## 1.1 Mapa endpointów

Role: **klient**, **pracownik** (`Employee/{email}`), **admin** (`Admin/{email}`). Role sprawdza tylko aplikacja (`home.dart:569-615`, `admin_panel.dart:60-105`).

| Endpoint | Metoda | Kto może wywołać | Czyje dane | Skąd ID | Problem | Decyzja |
|---|---|---|---|---|---|---|
| Firebase Auth (logowanie, rejestracja, reset) | `signIn…`, `createUser…`, `sendPasswordResetEmail` | każdy | własne | token | brak obsługi `too-many-requests`, komunikaty zdradzają istnienie konta | D9 |
| `users/{uid}` odczyt | `get` (`login.dart:50`) | zalogowany | własne / nieustalone | token | brak reguły w repo | D1, D2 |
| `users/{uid}` zapis | `set`, `update` (`database.dart:14-19`, `168-172`) | zalogowany | własne w UI | token | można dopisać dowolne pole (np. `role`) | D2 |
| `users` lista / usuwanie | `snapshots()`, `delete` (`admin_clients.dart`) | admin w UI, serwer nieustalony | wszyscy klienci | — | chronione tylko UI | D1 |
| `Admin/{id}`, `Employee/{id}` | `get`, `where email ==` | zalogowany | wpis roli | e-mail z tokenu | nie wiadomo, czy klient może nadać sobie rolę (T04) | D3 |
| `Booking` lista klienta | `snapshots()` całej kolekcji (`history.dart:260`) | **każdy zalogowany** | **wszystkich klientów** | SharedPreferences | **BOLA** — każdy czyta wszystkie rezerwacje | D4 |
| `Booking` nadchodzące | `where Email ==` (`home.dart:2953`) | zalogowany | dowolny podany e-mail | SharedPreferences | e-mail z żądania, nie z tokenu | D4 |
| `Booking` wolne terminy | `where groomerId, date` (`database.dart:149-166`) | zalogowany | cudze rezerwacje | — | zwraca dane osobowe zamiast samych godzin | D5 |
| `Booking` utworzenie | `add` (`book_appointment.dart:454`) | zalogowany | dowolna | SharedPreferences | wizyta na cudzy e-mail, cena liczona przez klienta | D4, D6 |
| `Booking` edycja / usunięcie | `update`, `delete` (`database.dart:37-42`, `80-88`) | zalogowany | dowolna o znanym ID | UI | A może zmienić lub usunąć wizytę B | D4 |
| `Booking` panele admina i pracownika | `where date`, `snapshots()` | admin/pracownik w UI | wszystkie | — | chronione tylko UI | D1, D4 |
| `feedback`, `reviews` | `add`, `snapshots()` | zalogowany | — | SharedPreferences / wolny tekst | podpis cudzym e-mailem, brak limitów (spam) | D7 |
| Treści salonu (`services`, `groomers`, `tips`, `announcements`, `galleryBeforeAfter`) | odczyt `snapshots()`, zapis `add/update/delete` | odczyt: zalogowany; zapis: admin w UI | publiczne | — | zapis chroniony tylko UI | D1 |
| Storage `avatars/{uid}` | `putData` (`profile.dart:121`) | zalogowany | własny | token | brak limitu typu i rozmiaru | D8 |
| Storage `gallery/`, `groomers/`, `services/`, `tips/` | `putData`, `putFile` | admin w UI | pliki salonu | — | klient może nadpisać zdjęcia | D8 |
| Konfiguracja Firebase | w APK (`firebase_options.dart`) | każdy | — | — | klucz publiczny, jedyną ochroną są reguły | D1, D10 |

## 1.2 Macierz autoryzacji

Konta testowe: A i B (zwykli klienci). Testy przez REST API Firestore z tokenem konta. Odmowa = `403 PERMISSION_DENIED`.

| Endpoint | Bez tokenu | Token A → obiekt A | Token A → obiekt B | Klient → funkcja admina |
|---|---|---|---|---|
| `GET Booking` (lista) | 403 | oczek. 403 / **obecnie 200** | oczek. 403 / **obecnie 200** | — |
| `GET/PATCH/DELETE Booking/{id}` | 403 | 200 | oczek. 403 / **odczyt 200**, reszta nieustalona | — |
| `PATCH Booking` z `Email`/`status` | — | oczek. 403 | oczek. 403 | — |
| `POST Booking` z e-mailem B | — | — | oczek. 403 / **obecnie przejdzie** | — |
| `GET/PATCH users/{uid}` | 403 | 200 (tylko `name`, `image`) | oczek. 403 | — |
| `GET/DELETE users` | 403 | — | — | oczek. 403 |
| `POST Admin/{e-mail A}` | 403 | — | — | oczek. 403 / **test krytyczny (T04)** |
| Zapis treści salonu | 403 | — | — | oczek. 403 |
| Wolne terminy | 403 | — | oczek. same godziny / **obecnie pełne dokumenty** | — |
| Storage `avatars/{uidB}`, `gallery/` | 403 | 200 | oczek. 403 | oczek. 403 |

### Scenariusze

| Scenariusz | Oczekiwane | U nas |
|---|---|---|
| Bez tokenu / zmieniony token | 403 | nieustalone po stronie reguł |
| Token A, obiekt B | 403 | **rezerwacje B czytelne dla A** |
| Dodatkowe pole `role` | odrzucone | klient wysyła pełną mapę, brak listy pól |
| Zbędne pola w odpowiedzi | tylko potrzebne | wolne terminy zwracają dane innych klientów |
| Klient → funkcja admina | 403 | panele chronione tylko w UI |
| 100 logowań na minutę | blokada | limit Firebase, aplikacja go nie obsługuje |
| Masowe rezerwacje / recenzje | limit | brak limitu |
| Sekrety w repo i APK | brak | tylko publiczny klucz Firebase/Maps |
| BaaS z pominięciem aplikacji | te same ograniczenia | **nie** — autoryzacja jest tylko w kliencie |

## 1.3 Decyzje

- **D1.** Reguły `firestore.rules` i `storage.rules` w repo, domyślnie `deny`; zapis treści salonu, lista i usuwanie `users` tylko dla `isAdmin()`. (OWASP API5)
- **D2.** Jawna lista pól przy zapisie: klient zmienia w `users` tylko `name` i `image`, w `Booking` nigdy `Email` ani `status`. (API3)
- **D3.** `Admin` i `Employee`: odczyt tylko własnego wpisu, `allow write: if false`, role nadawane z konsoli. (API5, T04)
- **D4.** `Booking` dostępne tylko dla właściciela (`Email == request.auth.token.email`) lub personelu; zapytania w kliencie filtrowane e-mailem z tokenu, nie z SharedPreferences. (API1)
- **D5.** Osobna kolekcja `slots` z samymi godzinami do sprawdzania wolnych terminów. (API3)
- **D6.** Walidacja rezerwacji w regułach: cena ≥ 0, termin w przyszłości, `notes` ≤ 500 znaków. (API6)
- **D7.** `feedback` i `reviews` powiązane z kontem z tokenu, z limitem długości. (API6)
- **D8.** Storage: awatar zapisuje tylko właściciel (obraz, < 5 MB); foldery salonu tylko admin. (API4, T12)
- **D9.** Obsługa `too-many-requests` i jeden komunikat błędu logowania. (API2)
- **D10.** Testy reguł w Firebase Emulator dla każdego wiersza macierzy; usunięcie nieużywanych `getBookings()` i `getUserByEmail()`. (API9)


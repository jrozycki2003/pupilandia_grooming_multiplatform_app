# Raport: wejścia do aplikacji — Pupilandia

**Przedmiot:** Bezpieczeństwo Aplikacji i Systemów Mobilnych, zajęcia 9  
**Autorzy:** Michał Dyrka, Jakub Różycki, Mateusz Sarwa  
**Data:** 11.12.2026  
**Stack:** Flutter + Firebase Auth + Cloud Firestore + Cloud Storage  
**Metoda:** Przegląd manifestu Android, komponentów Flutter, analizatora kodu i testów wejść na urządzeniu/emulatorze.

## 1.1 Mapa wejść

| Wejście | Adres / Identyfikator | Kto może wywołać | Parametry | Co uruchamia | Problem | Decyzja i źródło |
|---|---|---|---|---|---|---|
| Launcher Activity | `com.kuba.kubaproject/.MainActivity` | Dowolny proces / użytkownik | Brak / domyślne | Główny kontener aplikacji Flutter (`FlutterActivity`) | `exported="true"` (wymagane dla ikony startowej), brak weryfikacji poświadczeń przed przejściem do widoków | D1. Dostęp do ekranów wymaga autoryzacji w `AuthChecker` |
| Powiadomienia lokalne (Receiver) | `ScheduledNotificationReceiver` | System Android | Identyfikatory i dane przypomnienia | Wyświetlenie powiadomienia w pasku | Potencjalny wyciek danych osobowych na ekranie blokady | D2. `exported="false"`, neutralne komunikaty bez danych osobowych |
| Odbiornik restartu (Boot Receiver) | `ScheduledNotificationBootReceiver` | System Android (`BOOT_COMPLETED`) | Intenty systemowe | Przywracanie zaplanowanych przypomnień po restarcie | Nieznaczne ryzyko uruchomienia przez nieautoryzowany intent | D3. `exported="false"`, filtrowanie akcji systemowych |
| Formularz logowania / rejestracji | `lib/pages/login.dart`, `signup.dart` | Użytkownik w UI | Email, Hasło, Imię | Autentykacja Firebase Auth | Wprowadzanie niespotykanych znaków, zbyt długich ciągów lub skryptów | D4. Walidacja wyrażeniami regularnymi, sanitacja i obcinanie spacji |
| Formularz rezerwacji wizyty | `lib/pages/book_appointment.dart` | Zalogowany użytkownik | Data, Godzina, Usługa, Groomer, Uwagi | Utworzenie wpisu w Firestore (`Booking`) | Możliwość wstrzyknięcia skryptów (XSS/injection) w pole Uwag lub przeszacowanie ceny | D5. Walidacja długości uwag (max 500 znaków), walidacja ceny i logiki po stronie reguł Firestore oraz interfejsu |
| Wpis opinii i recenzji | `lib/pages/home.dart` (Dodaj opinię) | Zalogowany użytkownik | Treść opinii, Ocena | Zapis do kolekcji `reviews` | Zbyt długie teksty, próby XSS/złośliwego kodu | D6. Walidacja typu i długości wejścia, brak interpretacji kodu w widoku Flutter |
| Usługa uCrop (image_cropper) | `com.yalantis.ucrop.UCropActivity` | Aplikacja (wewnętrznie) | URI obrazu | Przycinanie zdjęcia profilowego | Zewnętrzny komponent przycinania zdjęć | D7. `exported="false"`, ograniczony tylko do wywołań wewnątrz aplikacji |

## 1.2 Wrogie dane — scenariusze

| Scenariusz | Co powinno się stać | Co dzieje się u nas | Czym sprawdzić → Dowód |
|---|---|---|---|
| Wywołanie MainActivity po wylogowaniu | Aplikacja powinna przekierować do ekranu logowania/onboardingu (`Onboarding`) | `AuthChecker` weryfikuje stan autentykacji Firebase i wyświetla onboarding | `adb shell am start -n com.kuba.kubaproject/.MainActivity` po wylogowaniu |
| Wstrzyknięcie znaków specjalnych (`'`, `<`, `>`, `script`) w pola tekstowe | Tekst traktowany jako zwykły ciąg znaków, brak wykonania kodu | Widoki Flutter renderują tekst bezpiecznie jako ciągi znaków (Canvas/TextKit), brak podatności XSS | Wpisanie `<script>alert(1)</script>` w pole Uwag przy rezerwacji |
| Bardzo długi ciąg znaków (np. 10 000 znaków w polu Uwag) | Aplikacja przycina tekst lub zgłasza błąd walidacji | Pole ma zdefiniowany limit długości `maxLength: 500` i walidator formularza | Wklejenie 10 000 znaków do pola uwag w formularzu |
| Wartości skrajne/ujemne w cenie rezerwacji | Odrzucenie wartości ujemnych lub modyfikacji ceny przez klienta | Przeliczanie ceny z definicji usługi w aplikacji oraz weryfikacja w regułach Firestore | Wysłanie zapytania z ujemną wartością `price` |
| Nieautoryzowane wywołanie komponentu `ScheduledNotificationBootReceiver` z zewnątrz | Odrzucenie wywołania z innych aplikacji | Komponent ma `exported="false"`, system uniemożliwia wywołanie z obcych aplikacji | `adb shell am broadcast -a android.intent.action.BOOT_COMPLETED -n com.kuba.kubaproject/...` z obcej aplikacji |
| Podstawienie pliku z rozszerzeniem innym niż obraz w edycji profilu | Odrzucenie pliku niewłaściwego typu | `ImagePicker` filtrowany do obrazów, dodatkowo reguły `storage.rules` sprawdzają `contentType.matches('image/.*')` | Wybór pliku non-image z dysku / emulatora |

## 1.3 Decyzje

- **D1.** Wszystkie kluczowe ekrany aplikacji chronione są przez widget `AuthChecker` w `main.dart`, który weryfikuje token Firebase Auth. (MASVS-PLATFORM-1)
- **D2.** Komponenty systemowe (`ScheduledNotificationReceiver`, `ScheduledNotificationBootReceiver`) posiadają flagę `android:exported="false"` w `AndroidManifest.xml`. (MASVS-PLATFORM-2)
- **D3.** Wszystkie formularze w aplikacji wykorzystują `FormState` z walidacją `TextFormField` (sprawdzanie poprawności formatu e-mail, ograniczenie długości uwag do 500 znaków). (MASVS-CODE-4)
- **D4.** Dane z wejść użytkownika renderowane są we Flutterze przy użyciu natywnych widgetów `Text`, co wyklucza podatności typu HTML/JS Injection (XSS). (MASVS-CODE-3)
- **D5.** Wykorzystano reguły bezpieczeństwa `firestore.rules` oraz `storage.rules` jako niezależną warstwę walidacji po stronie serwera/chmury. (MASVS-API-1)

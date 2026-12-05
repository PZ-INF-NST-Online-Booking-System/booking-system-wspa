# 03. Wymagania

## 3.1. Wymagania funkcjonalne

<!-- Priorytet MoSCoW: M (Must), S (Should), C (Could), W (Won't - tym razem nie). Źródło: kto/co zgłosiło wymaganie (INT-xx, wywiad z dnia 2026-11-21: U-xx ustalenie, S-xx kwestia otwarta, karta Z-01). -->

| ID    | Wymaganie (System musi/powinien…)                                                                                                                                                                                                                                            | Aktor                    | Priorytet | Źródło                              | Historyjki |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ | --------- | ----------------------------------- | ---------- |
| WF-01 | System musi umożliwiać Klientowi rezerwację wybranej Usługi u wybranego Pracownika w Wolnym terminie, bez zakładania konta. Rezerwacja ma od razu status POTWIERDZONA, bez akceptacji przez Usługodawcę.                                                                     | Klient                   | M         | INT-03, wywiad U-07, U-28           | US-01      |
| WF-02 | System powinien pozwalać Klientowi wybrać opcję „dowolny Pracownik” i przydzielać Rezerwację wolnemu Pracownikowi, przy czym właścicielka jest wybierana jako ostatnia w kolejności.                                                                                         | Klient                   | S         | wywiad U-12                         | US-02      |
| WF-03 | System musi wyznaczać Wolne terminy na podstawie Grafiku dostępności Pracownika, czasu trwania Usługi, Czasu buforowego danej Usługi, istniejących Rezerwacji, Horyzontu rezerwacji i Minimalnego wyprzedzenia oraz pokazywać na stronie wyłącznie terminy faktycznie wolne. | System                   | M         | wywiad U-09, U-10, U-11, U-28       | US-03      |
| WF-04 | System musi uniemożliwiać utworzenie dwóch Rezerwacji tego samego Pracownika na zachodzące na siebie Terminy.                                                                                                                                                                | System                   | M         | INT-01, wywiad U-05                 | US-04      |
| WF-05 | System musi wymagać przy Rezerwacji imienia, nazwiska, numeru telefonu i adresu e-mail oraz zgody na przetwarzanie danych, a nie zbierać adresu zamieszkania ani daty urodzenia. Przy Rezerwacji założonej przez Administratora adres e-mail jest opcjonalny (WF-06).        | Klient                   | M         | wywiad U-14                         | US-01      |
| WF-06 | System musi umożliwiać Administratorowi założenie Rezerwacji w imieniu Klienta, który zadzwonił, także gdy Klient nie ma adresu e-mail. Taki Klient dostaje Powiadomienia SMS-em.                                                                                            | Administrator            | M         | wywiad U-22, U-23, S-08             | US-05      |
| WF-07 | System musi umożliwiać Klientowi anulowanie Rezerwacji Linkiem do anulowania najpóźniej 24 godziny przed Terminem (Reguła anulowania).                                                                                                                                       | Klient                   | M         | INT-03, wywiad U-15                 | US-06      |
| WF-08 | System musi umożliwiać Administratorowi anulowanie Rezerwacji po upływie Reguły anulowania, gdy Klient odwoła ją telefonicznie. Taka Rezerwacja dostaje status ANULOWANA, a nie NIEOBECNA.                                                                                   | Administrator            | M         | wywiad U-15, U-16                   | US-07      |
| WF-09 | System powinien umożliwiać Administratorowi oznaczenie Nieobecności Klienta po upływie Terminu (status NIEOBECNA) i zapisywać liczbę Nieobecności przy danych Klienta, bez konieczności prowadzenia notatek o Kliencie (WF-16).                                              | Administrator            | S         | wywiad U-16, U-17, S-01             | US-08      |
| WF-10 | System powinien blokować samodzielną rezerwację na stronie dla Klienta, który ma dwie Nieobecności. Taki Klient może się umówić tylko przez Administratora.                                                                                                                  | System                   | S         | wywiad U-17, S-01                   | US-08      |
| WF-11 | System musi nie pozwalać zapisać Klienta na Usługę wymagającą Konsultacji, dopóki Klient nie odbył Konsultacji. Konsultacja jest Usługą o czasie 15 minut i cenie 0 zł.                                                                                                      | Klient                   | M         | wywiad U-08, S-07                   | US-09      |
| WF-12 | System musi umożliwiać Administratorowi prowadzenie katalogu Usług: nazwa, opis, czas trwania, cena, Czas buforowy, oznaczenie wymaganej Konsultacji i lista Pracowników wykonujących Usługę.                                                                                | Administrator            | M         | INT-01, wywiad U-08, U-11, U-29     | US-10      |
| WF-13 | System musi umożliwiać Administratorowi ustalanie Grafiku dostępności Pracownika (stała podstawa tygodniowa), dodawanie Wyjątków w grafiku i Dni wolnych oraz odwołanie całego dnia Pracownika także w trakcie dnia. Wolne terminy tego dnia od razu znikają ze strony.      | Administrator            | M         | wywiad U-13                         | US-15      |
| WF-14 | System musi pokazywać Administratorowi jeden kalendarz Rezerwacji całego Usługodawcy, ze wszystkimi Pracownikami.                                                                                                                                                            | Administrator            | M         | INT-01, wywiad U-01                 | US-11      |
| WF-15 | System powinien pokazywać zalogowanemu Pracownikowi jego własny dzień z Rezerwacjami i numerem telefonu Klienta. Pracownik nie widzi cennika i nie edytuje Grafików dostępności.                                                                                             | Pracownik                | S         | INT-02, wywiad U-21                 | US-12      |
| WF-16 | System mógłby prowadzić Kartotekę klientów z notatkami o Kliencie (numer farby, utleniacz, czas), widocznymi dla Administratora i Pracownika. Klient wskazał tę funkcję jako możliwą do pominięcia w pierwszej wersji.                                                       | Administrator, Pracownik | C         | wywiad U-18, S-01                   | -          |
| WF-17 | Jeśli Kartoteka klientów wejdzie do zakresu (WF-16), system musi wyróżniać w niej uczulenia i choroby skóry Klienta tak, by Pracownik zauważył je przed rozpoczęciem Usługi. Sposób wyróżnienia projektujemy w dokumencie 07 w M4.                                           | Pracownik                | C         | wywiad U-20, S-01                   | -          |
| WF-18 | System musi wysyłać Klientowi e-mailem Powiadomienia: potwierdzenie Rezerwacji, Przypomnienie przed Terminem i informację o Anulowaniu rezerwacji.                                                                                                                           | System                   | M         | INT-03, wywiad U-24, U-25           | US-13      |
| WF-19 | System powinien wysyłać Powiadomienia także SMS-em i pozwalać wybrać Kanał powiadomienia dla każdego typu Powiadomienia. Klient bez adresu e-mail dostaje potwierdzenie i Przypomnienie SMS-em.                                                                              | System                   | S         | wywiad U-24, U-25, S-08, karta Z-01 | US-13      |
| WF-20 | System powinien pokazywać Administratorowi przy Rezerwacji, że wysyłka Powiadomienia się nie udała, żeby mógł zadzwonić do Klienta.                                                                                                                                          | Administrator            | S         | wywiad U-26                         | US-17      |
| WF-21 | System powinien pozwalać Administratorowi oznaczyć przy Rezerwacji, że zadatek został przyjęty poza systemem.                                                                                                                                                                | Administrator            | S         | wywiad S-09                         | US-18      |
| WF-22 | System musi umożliwiać Administratorowi i Pracownikowi logowanie, zmianę i reset hasła. Klient rezerwuje bez konta.                                                                                                                                                          | Administrator, Pracownik | M         | INT-01, INT-02, 1.5                 | US-14      |
| WF-23 | System w tej wersji nie będzie przyjmował płatności ani zadatków online przy Rezerwacji.                                                                                                                                                                                     | Klient                   | W         | karta Z-01, wywiad S-06             | -          |
| WF-24 | System w tej wersji nie będzie obsługiwał wielu lokalizacji jednego Usługodawcy.                                                                                                                                                                                             | Administrator            | W         | wywiad U-06                         | -          |
| WF-25 | System musi umożliwiać Administratorowi ustawienie parametrów rezerwowania: strefy czasowej, Kroku terminu, Horyzontu rezerwacji, Minimalnego wyprzedzenia i Reguły anulowania.                                                                                              | Administrator            | M         | 1.5, wywiad U-09, U-10, U-15        | US-16      |

Aktor „System” oznacza zachowanie automatyczne, bez działania któregokolwiek z aktorów z sekcji 1.4. Wymagania o priorytecie Could nie mają historyjek, bo historyjki piszemy dla zakresu Must i Should.

Rozkład priorytetów: 14 Must, 7 Should, 2 Could, 2 Won't. Udział Must to 56% liczby wymagań, zgodnie z zasadą, że Must nie przekracza około 60% pracy.

## 3.2. Wymagania niefunkcjonalne

<!-- Każde wymaganie MUSI być mierzalne/weryfikowalne. Kategorie jakości wg ISO/IEC 25010 (wyd. 2023; w nawiasie nazwy z wyd. 2011). Wymagania prawne to ograniczenia spoza modelu jakości – zapisujemy je w tej samej tabeli z kategorią „Ograniczenie prawne”. -->

| ID     | Kategoria                                              | Wymaganie                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Miara / sposób weryfikacji                                                                                                                                                                                                                                                               | Priorytet | Źródło                         |
| ------ | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ------------------------------ |
| WNF-01 | Efektywność wydajnościowa                              | System zwraca listę Wolnych terminów wybranego Pracownika na wybrany dzień w czasie nieprzekraczającym 2 sekund dla 95% żądań przy 20 równoczesnych użytkownikach. Dane testowe odpowiadają skali Usługodawcy: ok. 100 wizyt tygodniowo, Rezerwacje w całym Horyzoncie rezerwacji (60 dni) oraz Grafiki dostępności czterech Pracowników z Wyjątkami w grafiku.                                                                                              | 95. percentyl czasu odpowiedzi ≤ 2 s. Test obciążeniowy: 20 wirtualnych użytkowników przez 10 minut na zbiorze danych opisanym w wymaganiu; pomiar od wysłania żądania do otrzymania odpowiedzi serwera.                                                                                 | M         | U-02, U-03, RB-03              |
| WNF-02 | Bezpieczeństwo                                         | Dane Klientów, w tym notatki o uczuleniach i chorobach skóry, jeśli Kartoteka klientów wejdzie do zakresu (WF-16, WF-17), są dostępne wyłącznie dla Administratora oraz dla Pracownika w zakresie Klientów z jego Rezerwacji. Klient nie ma dostępu do danych innych Klientów ani do notatek o sobie. Uprawnienia są sprawdzane po stronie serwera przy każdej chronionej operacji. Hasła są przechowywane wyłącznie jako skrót Argon2id albo bcrypt z solą. | 100% chronionych operacji z macierzy uprawnień (dokument 08) odrzuca żądanie roli bez uprawnień; 0 przypadków nieuprawnionego dostępu w testach ról Klienta, Pracownika i Administratora. Przegląd bazy danych: 0 haseł zapisanych jawnie albo w postaci odwracalnej.                    | M         | U-20, U-21                     |
| WNF-03 | Zdolność interakcji (użyteczność)                      | Mediana czasu dokonania samodzielnej Rezerwacji przez Klienta na publicznej stronie rezerwacji, od otwarcia strony do otrzymania potwierdzenia, nie przekracza 2 minut.                                                                                                                                                                                                                                                                                      | Mediana czasu ≤ 2 minuty. Test użyteczności z udziałem 5 osób, które wcześniej nie korzystały ze strony. Pomiar czasu wykonania pełnego procesu Rezerwacji.                                                                                                                              | M         | CEL-02                         |
| WNF-04 | Zdolność interakcji: inkluzywność (dostępność cyfrowa) | Publiczna strona rezerwacji, w pierwszej kolejności formularz wyboru Usługi, Pracownika i Wolnego terminu oraz proces potwierdzania Rezerwacji, spełnia wymagania WCAG 2.2 na poziomie AA.                                                                                                                                                                                                                                                                   | Audyt zgodności z WCAG 2.2 AA: testy automatyczne i manualne, obsługa klawiaturą, kontrola etykiet formularzy, kontrastu oraz komunikatów o błędach.                                                                                                                                     | S         | CEL-02                         |
| WNF-05 | Niezawodność                                           | Niedostępność serwera poczty albo bramki SMS nie blokuje zapisania Rezerwacji. Nieudana wysyłka Powiadomienia jest ponawiana co 15 minut aż do skutku, nie dłużej niż do Terminu Rezerwacji; trwałe odrzucenie (np. błędny numer telefonu) nie jest ponawiane. Status nieudanej wysyłki jest widoczny przy Rezerwacji (WF-20) najpóźniej minutę po pierwszej nieudanej próbie.                                                                               | Test integracyjny z atrapą dostawcy wyłączoną na 2 godziny: 100% Rezerwacji złożonych w czasie awarii zapisanych; 100% zaległych Powiadomień wysłanych w ciągu 15 minut od przywrócenia dostawcy; 0 Powiadomień utraconych; status nieudanej wysyłki widoczny w panelu w ciągu 1 minuty. | M         | U-23, U-25, U-26, 1.6.1, 1.6.2 |
| WNF-06 | Łatwość utrzymania (utrzymywalność)                    | Reguły biznesowe RB-01...RB-09 i wyznaczanie Wolnych terminów (WF-03) są pokryte testami automatycznymi uruchamianymi przy każdym PR, tak aby zmiana w logice rezerwacji nie wprowadziła niezauważenie kolizji Terminów.                                                                                                                                                                                                                                     | Każda reguła RB-xx ma co najmniej jeden test automatyczny oznaczony jej identyfikatorem; pokrycie gałęzi modułu wyznaczania Wolnych terminów ≥ 80% w raporcie z CI; PR z nieprzechodzącymi testami nie jest scalany.                                                                     | S         | RB-01...RB-09, CEL-03          |
| WNF-07 | Ograniczenie prawne (poza ISO 25010)                   | System przetwarza dane osobowe zgodnie z RODO i zbiera wyłącznie dane wymienione w WF-05. Dane osobowe Klienta są automatycznie usuwane albo anonimizowane po upływie okresu retencji liczonego od jego ostatniej Rezerwacji; Rezerwacje pozostają bez danych osobowych, na potrzeby mierników CEL-01...CEL-05. Okres retencji jest parametrem systemu: wartość proponuje zespół, a zatwierdza klient (S-02).                                                | Test mechanizmu z okresem retencji skróconym do 1 dnia: po jego upływie 0 rekordów z imieniem, nazwiskiem, numerem telefonu albo adresem e-mail Klienta, przy zachowanej liczbie Rezerwacji. Przegląd z checklistą z dokumentu 08.                                                       | M         | U-14, U-19, U-20, S-02         |

Obciążenie w WNF-01 wynika ze skali z wywiadu: dziś ok. 20 telefonów i 15 wiadomości dziennie (U-02). Nawet gdyby wszystkie te kontakty przeszły na stronę rezerwacji i skupiły się w jednej godzinie, daje to ok. 35 sesji na godzinę, czyli kilka równoczesnych; 20 równoczesnych użytkowników to kilkukrotny zapas na piątkowy szczyt i przeglądanie bez rezerwacji.

## 3.3. Historyjki użytkownika

<!--
Format: Jako <aktor> chcę <cel>, aby <korzyść>.
Kryteria akceptacji w formacie Given/When/Then (Zakładając/Gdy/Wtedy). Min. 2 kryteria na historyjkę, w tym 1 scenariusz błędny.
Historyjka spełnia INVEST.
-->

Dane w scenariuszach: Usługodawca ma Pracowników Kasię, Basię i Olę oraz właścicielkę (Administrator). Usługi z domyślnym Czasem buforowym (RB-05): „Strzyżenie damskie” 45 minut, 80 zł; „Manicure” 60 minut, 70 zł; „Koloryzacja” 150 minut, 300 zł; „Rozjaśnianie” 180 minut, 400 zł, wymaga Konsultacji; „Konsultacja” 15 minut, 0 zł. Dzień bieżący w scenariuszach: wtorek 8.12.2026, godz. 12:00. Szacunek: S, M albo L (wielkość pracy względem pozostałych historyjek).

### US-01: Rezerwacja wolnego terminu

**Jako** Klient **chcę** zarezerwować wybraną Usługę u wybranego Pracownika w Wolnym terminie bez zakładania konta, **aby** umówić się o dowolnej porze bez dzwonienia do salonu.

- Wymagania: WF-01, WF-05 · Reguły: RB-01, RB-08 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Udana rezerwacja
  Zakładając że Kasia ma Wolny termin w piątek 11.12.2026 o 10:00 na „Strzyżenie damskie”
  Gdy Klient wybierze tę Usługę, Kasię i ten Termin
  I poda imię Anna, nazwisko Nowak, telefon 600 100 200 i e-mail anna.nowak@example.com
  I zaznaczy zgodę na przetwarzanie danych
  Wtedy system utworzy Rezerwację ze statusem POTWIERDZONA (RB-01)
  I godzina 10:00 przestanie być Wolnym terminem u Kasi

Scenariusz: Brak wymaganych danych kontaktowych
  Zakładając że Kasia ma Wolny termin w piątek 11.12.2026 o 10:00
  Gdy Klient poda imię Anna i nazwisko Nowak, ale pominie numer telefonu
  Wtedy system nie utworzy Rezerwacji
  I pokaże komunikat, że numer telefonu jest wymagany (RB-08)

Scenariusz: Brak adresu e-mail przy samodzielnej rezerwacji
  Zakładając że Kasia ma Wolny termin w piątek 11.12.2026 o 10:00
  Gdy Klient poda imię Anna, nazwisko Nowak i telefon 600 100 200, ale pominie adres e-mail
  Wtedy system nie utworzy Rezerwacji
  I pokaże komunikat, że adres e-mail jest wymagany (RB-08)

Scenariusz: Brak zgody na przetwarzanie danych
  Zakładając że Klient wypełnił wszystkie dane kontaktowe wymagane przez RB-08
  Gdy nie zaznaczy zgody na przetwarzanie danych i kliknie „Zarezerwuj”
  Wtedy system nie utworzy Rezerwacji
  I pokaże komunikat o wymaganej zgodzie
```

### US-02: Wybór dowolnego Pracownika

**Jako** Klient **chcę** wybrać opcję „dowolny Pracownik”, **aby** umówić się na najbliższy termin, gdy nie zależy mi na konkretnej osobie.

- Wymagania: WF-02 · Priorytet: S · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Przydział do wolnego Pracownika
  Zakładając że w piątek 11.12.2026 o 12:00 wolne są Ola i właścicielka, a Kasia i Basia mają Rezerwacje
  Gdy Klient wybierze „Strzyżenie damskie” i opcję „dowolny Pracownik” na ten Termin
  Wtedy system przydzieli Rezerwację Oli
  I właścicielka pozostanie wolna

Scenariusz: Właścicielka jest wybierana jako ostatnia
  Zakładając że w piątek 11.12.2026 o 12:00 wolna jest tylko właścicielka
  Gdy Klient wybierze „Strzyżenie damskie” i opcję „dowolny Pracownik” na ten Termin
  Wtedy system przydzieli Rezerwację właścicielce

Scenariusz: Brak wolnego Pracownika
  Zakładając że w piątek 11.12.2026 o 12:00 wszyscy Pracownicy mają Rezerwacje
  Gdy Klient wybierze opcję „dowolny Pracownik”
  Wtedy system nie zaproponuje godziny 12:00 jako Wolnego terminu
```

### US-03: Wyznaczanie Wolnych terminów

**Jako** Klient **chcę** widzieć wyłącznie terminy faktycznie wolne, **aby** nie rezerwować godziny, której salon i tak nie obsłuży.

- Wymagania: WF-03 · Reguły: RB-03, RB-04, RB-05 · Priorytet: M · Szacunek: L

**Kryteria akceptacji:**

```gherkin
Scenariusz: Horyzont rezerwacji
  Zakładając że dziś jest wtorek 8.12.2026 i obowiązuje Horyzont rezerwacji z RB-03
  Gdy Klient przegląda Wolne terminy Kasi
  Wtedy najpóźniejszym pokazanym dniem jest 6.02.2027
  I terminy od 7.02.2027 nie są pokazywane

Scenariusz: Minimalne wyprzedzenie
  Zakładając że dziś jest wtorek 8.12.2026, godz. 12:00, a Ola ma wolne godziny 13:00 i 14:00
  Gdy Klient przegląda Wolne terminy Oli na dziś
  Wtedy godzina 13:00 nie jest pokazywana (RB-04)
  I godzina 14:00 jest pokazywana

Scenariusz: Czas buforowy po Usłudze
  Zakładając że Kasia ma Rezerwację „Strzyżenie damskie” w piątek 11.12.2026 o 10:00-10:45
  Gdy Klient przegląda Wolne terminy Kasi na ten dzień
  Wtedy najwcześniejszy Wolny termin po tej Rezerwacji to 11:00 (RB-05)
  I godzina 10:45 nie jest pokazywana

Scenariusz: Pracownik nie pracuje w danym dniu
  Zakładając że Basia pracuje w poniedziałki, środy i piątki
  Gdy Klient przegląda Wolne terminy Basi na wtorek 15.12.2026
  Wtedy system nie pokazuje żadnego Wolnego terminu
```

### US-04: Zabezpieczenie przed podwójną rezerwacją

**Jako** Administrator **chcę**, aby system nie przyjmował dwóch Rezerwacji tego samego Pracownika na ten sam czas, **aby** nie przepraszać Klienta rabatem za kolizję terminów.

- Wymagania: WF-04 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Dwóch Klientów wybiera ten sam Termin
  Zakładając że Ola ma Wolny termin w piątek 11.12.2026 o 14:00
  I Anna Nowak i Maria Kowalska otworzyły formularz tej Rezerwacji
  Gdy Anna zatwierdzi Rezerwację jako pierwsza
  I potem Maria zatwierdzi Rezerwację na ten sam Termin
  Wtedy system utworzy tylko Rezerwację Anny
  I pokaże Marii komunikat, że Termin został zajęty
  I zaproponuje inne Wolne terminy

Scenariusz: Rezerwacja zachodząca na trwającą Usługę
  Zakładając że Kasia ma Rezerwację „Koloryzacja” w piątek 11.12.2026 o 10:00-12:30
  Gdy Administrator spróbuje założyć dla Kasi Rezerwację „Strzyżenie damskie” na 11:00
  Wtedy system nie utworzy Rezerwacji
  I pokaże komunikat o kolizji z istniejącą Rezerwacją
```

### US-05: Rezerwacja telefoniczna założona przez Administratora

**Jako** Administrator **chcę** założyć Rezerwację w imieniu Klienta, który zadzwonił, także gdy nie ma adresu e-mail, **aby** nie odmawiać stałym Klientom, którzy nie korzystają z poczty.

- Wymagania: WF-06 · Reguły: RB-01, RB-08 · Priorytet: M · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Rezerwacja dla Klienta bez e-maila
  Zakładając że Kasia ma Wolny termin w poniedziałek 14.12.2026 o 9:00 na „Strzyżenie damskie”
  Gdy Administrator założy Rezerwację dla Zofii Wiśniewskiej, telefon 600 200 300, bez adresu e-mail
  Wtedy system utworzy Rezerwację ze statusem POTWIERDZONA (RB-01)
  I wybierze dla Zofii Wiśniewskiej wyłącznie kanał SMS (RB-08)

Scenariusz: Brak numeru telefonu
  Zakładając że Administrator zakłada Rezerwację dla Zofii Wiśniewskiej
  Gdy pominie numer telefonu
  Wtedy system nie utworzy Rezerwacji
  I pokaże komunikat, że numer telefonu jest wymagany (RB-08)
```

### US-06: Anulowanie Rezerwacji przez Klienta

**Jako** Klient **chcę** anulować swoją Rezerwację linkiem z wiadomości, **aby** zwolnić Termin bez dzwonienia do salonu.

- Wymagania: WF-07 · Reguły: RB-06, RB-09 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Anulowanie w granicach Reguły anulowania
  Zakładając że Anna Nowak ma Rezerwację u Kasi w piątek 11.12.2026 o 10:00
  Gdy w czwartek 10.12.2026 o 9:00 użyje Linku do anulowania
  Wtedy Rezerwacja dostanie status ANULOWANA
  I godzina 10:00 u Kasi znów będzie Wolnym terminem
  I Anna dostanie informację o Anulowaniu rezerwacji (RB-09)

Scenariusz: Anulowanie po upływie Reguły anulowania
  Zakładając że Anna Nowak ma Rezerwację u Kasi w piątek 11.12.2026 o 10:00
  Gdy w czwartek 10.12.2026 o 11:00 użyje Linku do anulowania
  Wtedy Rezerwacja zachowa dotychczasowy status (RB-06)
  I system pokaże komunikat z prośbą o kontakt telefoniczny z salonem
```

### US-07: Anulowanie Rezerwacji przez Administratora po upływie Reguły anulowania

**Jako** Administrator **chcę** anulować Rezerwację na telefoniczną prośbę Klienta, gdy jego link już nie działa, **aby** odróżnić Klienta, który uprzedził, od takiego, który nie przyszedł.

- Wymagania: WF-08 · Reguły: RB-06 · Priorytet: M · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Telefoniczne odwołanie po upływie Reguły anulowania
  Zakładając że Anna Nowak ma Rezerwację u Kasi w piątek 11.12.2026 o 10:00
  I w piątek 11.12.2026 o 8:00 zadzwoniła z prośbą o odwołanie
  Gdy Administrator anuluje tę Rezerwację
  Wtedy Rezerwacja dostanie status ANULOWANA, a nie NIEOBECNA (RB-06)
  I godzina 10:00 u Kasi znów będzie Wolnym terminem

Scenariusz: Anulowanie po upływie Terminu
  Zakładając że Rezerwacja Anny Nowak u Kasi była w piątek 11.12.2026 o 10:00
  Gdy w piątek 11.12.2026 o 15:00 Administrator spróbuje ją anulować
  Wtedy system nie zmieni statusu Rezerwacji
  I zaproponuje oznaczenie Nieobecności zamiast Anulowania
```

### US-08: Oznaczenie Nieobecności i blokada samodzielnej rezerwacji

**Jako** Administrator **chcę** oznaczać Klientów, którzy nie przyszli, i blokować im samodzielną rezerwację po powtórzeniu, **aby** nie tracić kolejnych godzin pracy na osoby, które nie przychodzą.

- Wymagania: WF-09, WF-10 · Reguły: RB-07 · Priorytet: S · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Oznaczenie pierwszej Nieobecności
  Zakładając że Termin Rezerwacji Anny Nowak minął w piątek 11.12.2026 o 10:45, a Anna nie przyszła i nie odwołała Rezerwacji
  I Anna nie ma wcześniej żadnej Nieobecności
  Gdy Administrator oznaczy Nieobecność
  Wtedy Rezerwacja dostanie status NIEOBECNA
  I liczba Nieobecności Anny wyniesie 1
  I Anna nadal może rezerwować samodzielnie

Scenariusz: Blokada po drugiej Nieobecności
  Zakładając że Anna Nowak, telefon 600 100 200, ma jedną Nieobecność
  Gdy Administrator oznaczy jej drugą Nieobecność
  Wtedy Anna dostanie blokadę samodzielnej rezerwacji (RB-07)

Scenariusz: Klient z blokadą próbuje zarezerwować na stronie
  Zakładając że Anna Nowak, telefon 600 100 200, ma blokadę samodzielnej rezerwacji
  Gdy na publicznej stronie rezerwacji poda telefon 600 100 200 i kliknie „Zarezerwuj”
  Wtedy system nie utworzy Rezerwacji (RB-07)
  I pokaże komunikat z prośbą o kontakt telefoniczny z salonem

Scenariusz: Zdjęcie blokady
  Zakładając że Anna Nowak ma blokadę samodzielnej rezerwacji
  Gdy Administrator zdejmie blokadę
  Wtedy Anna znów będzie mogła rezerwować samodzielnie

Scenariusz: Oznaczenie Nieobecności przed upływem Terminu
  Zakładając że Termin Rezerwacji Anny Nowak jest w piątek 18.12.2026 o 10:00
  Gdy Administrator w środę 16.12.2026 spróbuje oznaczyć Nieobecność
  Wtedy system nie zmieni statusu Rezerwacji
  I pokaże komunikat, że Termin jeszcze nie minął
```

### US-09: Konsultacja przed rozjaśnianiem

**Jako** Klient **chcę**, żeby system wymagał Konsultacji przed rezerwacją rozjaśniania, **aby** fryzjerka mogła ocenić moje włosy, zanim zarezerwuję kilka godzin.

- Wymagania: WF-11 · Reguły: RB-02 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Rezerwacja po odbytej Konsultacji
  Zakładając że Ewa Zielińska ma Rezerwację „Konsultacja” u Kasi w statusie ZREALIZOWANA
  Gdy wybierze Usługę „Rozjaśnianie” u Kasi i Wolny termin
  Wtedy system utworzy Rezerwację na „Rozjaśnianie”

Scenariusz: Brak Konsultacji
  Zakładając że Ewa Zielińska nie ma żadnej Rezerwacji „Konsultacja”
  Gdy wybierze Usługę „Rozjaśnianie”
  Wtedy system nie pozwoli zarezerwować Terminu (RB-02)
  I zaproponuje Wolne terminy Usługi „Konsultacja”

Scenariusz: Konsultacja jeszcze się nie odbyła
  Zakładając że Ewa Zielińska ma Rezerwację „Konsultacja” w statusie POTWIERDZONA na piątek 18.12.2026
  Gdy w środę 16.12.2026 wybierze Usługę „Rozjaśnianie”
  Wtedy system nie pozwoli zarezerwować Terminu (RB-02)
```

### US-10: Katalog Usług

**Jako** Administrator **chcę** prowadzić katalog Usług z czasem trwania, ceną i Czasem buforowym, **aby** strona rezerwacji pokazywała aktualną ofertę.

- Wymagania: WF-12 · Reguły: RB-05 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Dodanie Usługi z Czasem buforowym
  Zakładając że Administrator jest zalogowany
  Gdy doda Usługę „Koloryzacja”, 150 minut, 300 zł, Czas buforowy 30 minut, wykonywaną przez Kasię
  Wtedy Usługa pojawi się na stronie rezerwacji
  I Czas buforowy będzie liczony zgodnie z RB-05

Scenariusz: Usługa bez czasu trwania
  Zakładając że Administrator dodaje Usługę „Manicure”
  Gdy pominie czas trwania
  Wtedy system nie zapisze Usługi
  I pokaże komunikat o wymaganym czasie trwania
```

### US-11: Kalendarz Rezerwacji całego Usługodawcy

**Jako** Administrator **chcę** widzieć jeden kalendarz Rezerwacji wszystkich Pracowników, **aby** nie pytać Pracowników, kto ma zapisane które godziny.

- Wymagania: WF-14 · Priorytet: M · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Kalendarz dnia
  Zakładając że w piątek 11.12.2026 Kasia ma Rezerwację o 10:00, a Ola o 14:00
  Gdy Administrator otworzy kalendarz na ten dzień
  Wtedy zobaczy obie Rezerwacje z Usługą, Klientem i Pracownikiem

Scenariusz: Brak dostępu Pracownika do całego kalendarza
  Zakładając że Kasia jest zalogowana jako Pracownik
  Gdy spróbuje otworzyć kalendarz całego Usługodawcy
  Wtedy system odmówi dostępu
```

### US-12: Widok dnia Pracownika

**Jako** Pracownik **chcę** widzieć po zalogowaniu swój dzień z Rezerwacjami i numerem telefonu Klienta, **aby** nie dostawać rano zdjęcia kalendarza od właścicielki.

- Wymagania: WF-15 · Priorytet: S · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Własny dzień Pracownika
  Zakładając że Kasia ma w piątek 11.12.2026 Rezerwację Anny Nowak, telefon 600 100 200, o 10:00
  I Ola ma Rezerwację tego dnia o 14:00
  Gdy Kasia zaloguje się i otworzy widok tego dnia
  Wtedy zobaczy Rezerwację Anny Nowak z numerem telefonu
  I nie zobaczy Rezerwacji Oli

Scenariusz: Ograniczone uprawnienia Pracownika
  Zakładając że Kasia jest zalogowana jako Pracownik
  Gdy spróbuje zmienić cenę Usługi „Koloryzacja” albo Grafik dostępności Oli
  Wtedy system odmówi dostępu
  I Kasia nie zobaczy cennika Usług
```

### US-13: Powiadomienia o Rezerwacji

**Jako** Klient **chcę** dostawać potwierdzenie Rezerwacji i Przypomnienie przed Terminem kanałem, który czytam, **aby** nie zapomnieć o umówionej Usłudze.

- Wymagania: WF-18, WF-19 · Reguły: RB-08, RB-09 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Potwierdzenie Rezerwacji
  Zakładając że Anna Nowak ma adres e-mail anna.nowak@example.com
  Gdy zarezerwuje Usługę
  Wtedy dostanie potwierdzenie Rezerwacji e-mailem (RB-09)

Scenariusz: Przypomnienie dzień przed Terminem
  Zakładając że Anna Nowak ma Rezerwację w piątek 11.12.2026 o 10:00
  Gdy nadejdzie czwartek 10.12.2026, godz. 18:00
  Wtedy system wyśle Annie Przypomnienie (RB-09)

Scenariusz: Rezerwacja złożona po godzinie Przypomnienia
  Zakładając że Anna Nowak składa Rezerwację w czwartek 10.12.2026 o 19:00 na piątek 11.12.2026 o 10:00
  Gdy Rezerwacja zostanie utworzona
  Wtedy system nie wyśle Przypomnienia (RB-09)

Scenariusz: Klient bez adresu e-mail
  Zakładając że Zofia Wiśniewska ma telefon 600 200 300 i nie ma adresu e-mail
  Gdy Administrator założy jej Rezerwację
  Wtedy Zofia dostanie potwierdzenie SMS-em (RB-08)

Scenariusz: Wybór Kanału powiadomienia dla typu Powiadomienia
  Zakładając że Administrator ustawił dla Przypomnienia kanał SMS, a dla potwierdzenia e-mail
  Gdy Anna Nowak zarezerwuje Usługę
  Wtedy potwierdzenie dostanie e-mailem
  I Przypomnienie dostanie SMS-em
```

### US-14: Logowanie do panelu

**Jako** Administrator albo Pracownik **chcę** zalogować się do panelu oraz zmienić albo zresetować hasło, **aby** mieć dostęp do swoich funkcji bez pomocy innych osób.

- Wymagania: WF-22 · Priorytet: M · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Poprawne logowanie
  Zakładając że Kasia ma konto Pracownika
  Gdy poda poprawny login i hasło
  Wtedy system pokaże jej widok dnia Pracownika

Scenariusz: Błędne hasło
  Zakładając że Kasia ma konto Pracownika
  Gdy poda niepoprawne hasło
  Wtedy system nie zaloguje jej
  I pokaże komunikat o błędnych danych logowania

Scenariusz: Reset hasła
  Zakładając że Kasia zapomniała hasła
  Gdy poprosi o reset hasła
  Wtedy dostanie wiadomość z odnośnikiem do ustawienia nowego hasła

Scenariusz: Zmiana hasła
  Zakładając że Kasia jest zalogowana jako Pracownik
  Gdy poda obecne hasło i nowe hasło
  Wtedy system zapisze nowe hasło
  I przy następnym logowaniu dotychczasowe hasło nie zadziała

Scenariusz: Zmiana hasła z błędnym obecnym hasłem
  Zakładając że Kasia jest zalogowana jako Pracownik
  Gdy poda niepoprawne obecne hasło i nowe hasło
  Wtedy system nie zmieni hasła
  I pokaże komunikat o błędnym obecnym haśle
```

### US-15: Grafik dostępności Pracownika

**Jako** Administrator **chcę** ustalać Grafik dostępności Pracowników z Wyjątkami w grafiku i Dniami wolnymi, **aby** strona rezerwacji pokazywała tylko godziny, w których Pracownik naprawdę pracuje.

- Wymagania: WF-13 · Priorytet: M · Szacunek: M

**Kryteria akceptacji:**

```gherkin
Scenariusz: Grafik stały i Wyjątek w grafiku
  Zakładając że Basia pracuje w poniedziałki, środy i piątki w godzinach 9:00-17:00
  Gdy Administrator doda Wyjątek w grafiku na środę 16.12.2026 w godzinach 12:00-20:00
  Wtedy 16.12.2026 Wolne terminy Basi będą wyznaczane dla godzin 12:00-20:00
  I w pozostałych dniach dla godzin 9:00-17:00

Scenariusz: Odwołanie całego dnia w trakcie dnia
  Zakładając że Basia ma w środę 9.12.2026 Wolne terminy na cały dzień
  Gdy Administrator w środę 9.12.2026 o 8:30 oznaczy ten dzień jako Dzień wolny Basi
  Wtedy Wolne terminy Basi na 9.12.2026 natychmiast znikną ze strony rezerwacji

Scenariusz: Wyjątek w grafiku z niepoprawnymi godzinami
  Zakładając że Administrator dodaje Wyjątek w grafiku Basi na środę 16.12.2026
  Gdy poda godzinę rozpoczęcia 20:00 i godzinę zakończenia 12:00
  Wtedy system nie zapisze Wyjątku w grafiku
  I pokaże komunikat o niepoprawnym przedziale godzin
```

### US-16: Parametry rezerwowania

**Jako** Administrator **chcę** ustawiać parametry rezerwowania, **aby** dopasować zasady zapisu do salonu bez udziału programisty.

- Wymagania: WF-25 · Reguły: RB-03, RB-04 · Priorytet: M · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Zmiana Horyzontu rezerwacji
  Zakładając że Administrator ustawił Horyzont rezerwacji na 90 dni
  Gdy Klient przegląda Wolne terminy we wtorek 8.12.2026
  Wtedy najpóźniejszym pokazanym dniem jest 8.03.2027 (RB-03)

Scenariusz: Niepoprawna wartość parametru
  Zakładając że Administrator zmienia Minimalne wyprzedzenie
  Gdy wpisze wartość ujemną
  Wtedy system nie zapisze zmiany
  I pokaże komunikat o niepoprawnej wartości
```

### US-17: Nieudana wysyłka Powiadomienia

**Jako** Administrator **chcę** widzieć przy Rezerwacji, że Powiadomienie nie zostało wysłane, **aby** zadzwonić do Klienta, zanim zapomni o wizycie.

- Wymagania: WF-20 · Priorytet: S · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Nieudana wysyłka Powiadomienia
  Zakładając że wysłanie Powiadomienia o Rezerwacji Anny Nowak nie powiodło się
  Gdy Administrator otworzy tę Rezerwację
  Wtedy zobaczy oznaczenie, że Powiadomienie nie zostało wysłane
  I zobaczy numer telefonu Anny Nowak

Scenariusz: Klient bez adresu e-mail przy awarii bramki SMS
  Zakładając że Zofia Wiśniewska, telefon 600 200 300, nie ma adresu e-mail
  I bramka SMS jest niedostępna
  Gdy Administrator założy jej Rezerwację
  Wtedy Rezerwacja zostanie zapisana
  I przy Rezerwacji będzie widoczne oznaczenie, że potwierdzenie nie zostało wysłane

Scenariusz: Udana wysyłka Powiadomienia
  Zakładając że Powiadomienie o Rezerwacji Marii Kowalskiej zostało wysłane
  Gdy Administrator otworzy tę Rezerwację
  Wtedy nie zobaczy oznaczenia o nieudanej wysyłce
```

### US-18: Zadatek przyjęty poza systemem

**Jako** Administrator **chcę** oznaczyć przy Rezerwacji, że zadatek został przyjęty poza systemem, **aby** dane o Rezerwacjach zgadzały się z tym, co faktycznie wpłynęło na kasę.

- Wymagania: WF-21 · Priorytet: S · Szacunek: S

**Kryteria akceptacji:**

```gherkin
Scenariusz: Oznaczenie przyjętego zadatku
  Zakładając że Ewa Zielińska ma Rezerwację „Rozjaśnianie” u Kasi w piątek 18.12.2026 o 10:00
  I zapłaciła w salonie zadatek 50 zł
  Gdy Administrator oznaczy przy tej Rezerwacji przyjęty zadatek
  Wtedy oznaczenie będzie widoczne przy Rezerwacji w kalendarzu Usługodawcy
  I system nie przyjmie ani nie rozliczy żadnej płatności (WF-23)

Scenariusz: Pracownik nie oznacza zadatku
  Zakładając że Kasia jest zalogowana jako Pracownik
  Gdy spróbuje oznaczyć przyjęty zadatek przy Rezerwacji Ewy Zielińskiej
  Wtedy system odmówi dostępu
```

## 3.4. Reguły biznesowe

<!-- Reguła opisuje, jak działa dziedzina, niezależnie od ekranu i technologii. Scenariusze w historyjkach przywołują regułę przez identyfikator, zamiast powtarzać jej treść. Źródło: ustalenia z wywiadu (U-xx) w protokole z 2026-11-21. -->

| ID    | Reguła                                                                                                                                                                                                                                                                                | Źródło     | Dotyczy                           |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | --------------------------------- |
| RB-01 | Rezerwacja złożona na Wolny termin otrzymuje status POTWIERDZONA w chwili zapisania. Usługodawca nie zatwierdza jej osobno i nie ma stanu oczekiwania na potwierdzenie.                                                                                                               | U-07       | WF-01, US-01                      |
| RB-02 | Na Usługę oznaczoną jako wymagającą Konsultacji Klient może zarezerwować Termin tylko wtedy, gdy ma Rezerwację Konsultacji w statusie ZREALIZOWANA. Konsultacja jest Usługą o czasie trwania 15 minut i cenie 0 zł.                                                                   | U-08       | WF-11, WF-12, US-09               |
| RB-03 | Klient może rezerwować Terminy wyłącznie w Horyzoncie rezerwacji, domyślnie 60 dni od dnia złożenia Rezerwacji. Terminów późniejszych system nie pokazuje.                                                                                                                            | U-09       | WF-03, WF-25, US-03               |
| RB-04 | Między złożeniem Rezerwacji a jej Terminem musi minąć co najmniej Minimalne wyprzedzenie, domyślnie 2 godziny. Terminów bliższych system nie pokazuje.                                                                                                                                | U-10       | WF-03, WF-25, US-03               |
| RB-05 | Po każdej Rezerwacji system blokuje u tego samego Pracownika Czas buforowy przypisany do Usługi: domyślnie 5 minut po manicure, 15 minut po strzyżeniu, 30 minut po koloryzacji. Czas buforowy liczy się do kolizji Terminów tak samo jak czas trwania Usługi.                        | U-11       | WF-03, WF-12, US-03               |
| RB-06 | Klient może anulować Rezerwację Linkiem do anulowania najpóźniej 24 godziny przed Terminem (Reguła anulowania). Po upływie tego czasu link przestaje działać i Rezerwację może anulować wyłącznie Administrator; taka Rezerwacja otrzymuje status ANULOWANA, a nie NIEOBECNA.         | U-15, U-16 | WF-07, WF-08, US-06, US-07        |
| RB-07 | Klient, który ma dwie Nieobecności, traci możliwość samodzielnej rezerwacji na publicznej stronie rezerwacji. Rezerwację dla takiego Klienta może założyć wyłącznie Administrator, który decyduje o tym indywidualnie. Blokadę zdejmuje Administrator.                                | U-17       | WF-09, WF-10, US-08               |
| RB-08 | Każda Rezerwacja wymaga numeru telefonu Klienta. Adres e-mail jest wymagany przy Rezerwacji złożonej samodzielnie przez Klienta, a opcjonalny przy Rezerwacji założonej przez Administratora. Klient bez adresu e-mail dostaje Powiadomienia wyłącznie kanałem SMS.                   | U-14, U-23 | WF-05, WF-06, WF-19, US-01, US-05 |
| RB-09 | Potwierdzenie Rezerwacji wysyłane jest niezwłocznie po jej złożeniu, informacja o Anulowaniu rezerwacji niezwłocznie po anulowaniu, a Przypomnienie dzień przed Terminem o godzinie 18.00. Rezerwacja złożona po tej godzinie w dniu poprzedzającym Termin nie dostaje Przypomnienia. | U-25       | WF-18, WF-19, US-13               |

Dwie rzeczy, których klient nie rozstrzygnął i które domykamy w M3, przy modelu dziedziny:

- **Okres ważności Konsultacji (RB-02).** Nie ustalono, czy Konsultacja odbyta pół roku wcześniej nadal uprawnia do rezerwacji rozjaśniania. Do czasu rozstrzygnięcia przyjmujemy, że uprawnia bez ograniczenia czasowego.
- **Zerowanie licznika Nieobecności (RB-07).** Nie ustalono, czy licznik zeruje się po jakimś czasie albo po zrealizowanej wizycie. Do czasu rozstrzygnięcia licznik nie zeruje się samoczynnie.

Drugie Przypomnienie, wysyłane rano w dniu wizyty, o które pytał klient (U-25), nie wchodzi do zakresu MVP. Służy głównie usługodawcy, który chce zdążyć obsadzić zwolniony Termin, a nie Klientowi, i wraca jako kandydat na rozszerzenie po MVP.

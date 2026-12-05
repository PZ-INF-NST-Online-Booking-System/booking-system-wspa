# 05. Architektura systemu

## 5.1. Styl architektoniczny i uzasadnienie

<!-- np. monolit modularny / trójwarstwowa aplikacja web / SPA + REST API. Szczegółowe uzasadnienia w ADR. -->

## 5.2. Diagram kontekstu (C4, poziom 1)

```mermaid
flowchart LR
    subgraph ACTORS["Użytkownicy systemu"]
        direction TB
        K["Klient<br/>Rezerwuje i anuluje wizyty, bez konta"]
        P["Pracownik<br/>Przegląda swój dzień z Rezerwacjami"]
        A["Administrator<br/>Właścicielka lub recepcja<br/>Zarządza Usługami, Pracownikami,<br/>Grafikami, Rezerwacjami i konfiguracją"]
    end

    SYS["SYSTEM REZERWACJI WIZYT<br/>Obsługa rezerwacji wizyt w salonie"]

    subgraph EXTERNAL["Systemy zewnętrzne"]
        direction TB
        MAIL["Serwer poczty elektronicznej"]
        SMS["Bramka SMS"]
    end

    K -->|"HTTPS: wybór Usługi, Pracownika i Terminu,<br/>dane kontaktowe, Link do anulowania"| SYS
    P -->|"HTTPS: logowanie, widok dnia<br/>z Rezerwacjami i telefonem Klienta"| SYS
    A -->|"HTTPS: Rezerwacje telefoniczne, kalendarz,<br/>Usługi, Grafiki, parametry, status wysyłki"| SYS

    SYS -->|"SMTP: treść Powiadomienia<br/>i adres e-mail Klienta"| MAIL
    SYS -->|"API operatora: treść Powiadomienia<br/>i numer telefonu Klienta"| SMS

    MAIL -.->|"e-mail: potwierdzenie, Przypomnienie,<br/>informacja o Anulowaniu rezerwacji"| K
    SMS -.->|"SMS: potwierdzenie, Przypomnienie,<br/>informacja o Anulowaniu rezerwacji"| K
```

Linie ciągłe to komunikacja z systemem, przerywane to dostarczenie Powiadomienia do Klienta poza systemem. Odpowiedź serwera poczty i bramki SMS (przyjęcie albo odrzucenie wiadomości) jest podstawą statusu wysyłki widocznego dla Administratora (WF-20).

### Tabela systemów zewnętrznych

Pełny opis współpracy, ograniczeń i decyzji: sekcje [1.6.1](01_wizja_i_zakres.md#161-serwer-poczty-elektronicznej) i [1.6.2](01_wizja_i_zakres.md#162-bramka-sms).

| System                       | Co przekazujemy                                                                                       | Kierunek                                                                           | Zachowanie przy awarii                                                                                                                                                |
| ---------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Serwer poczty elektronicznej | Adres e-mail i imię Klienta, data i godzina Terminu, nazwa Usługi, imię Pracownika, Status rezerwacji | System → serwer (SMTP); w odpowiedzi przyjęcie albo odrzucenie wiadomości          | Rezerwacja zostaje zapisana; wiadomość dostaje status nieudanej wysyłki, widoczny przy Rezerwacji, i jest wysyłana ponownie (WNF-05).                                 |
| Bramka SMS                   | Numer telefonu Klienta i treść wiadomości: data i godzina Terminu, nazwa Usługi, imię Pracownika      | System → bramka (API operatora); w odpowiedzi przyjęcie albo odrzucenie wiadomości | Jak wyżej. Klient z adresem e-mail może dostać Powiadomienie drugim kanałem; Klienta bez adresu e-mail Administrator widzi przy Rezerwacji i musi do niego zadzwonić. |

## 5.3. Diagram kontenerów (C4, poziom 2)

```mermaid
flowchart LR
    U((Użytkownik)) -->|HTTPS| FE[Aplikacja SPA<br/>React]
    FE -->|REST/JSON| BE[Backend API<br/>np. Spring Boot / ASP.NET / Django]
    BE -->|SQL| DB[(Baza danych<br/>PostgreSQL)]
    BE -->|SMTP| MAIL[Serwer e-mail]
```

| Kontener | Technologia | Odpowiedzialność |
| -------- | ----------- | ---------------- |
|          |             |                  |

## 5.4. Komponenty (C4, poziom 3) – dla backendu

<!-- Moduły/komponenty i ich zależności. -->

## 5.5. Projekt API

<!-- Lista endpointów (lub odnośnik do pliku OpenAPI w docs/api/openapi.yaml). -->

| Metoda | Ścieżka           | Opis                  | Uprawnienia | UC/US |
| ------ | ----------------- | --------------------- | ----------- | ----- |
| POST   | /api/reservations | Utworzenie rezerwacji | Klient      | UC-01 |

## 5.6. Stos technologiczny (propozycja dla cz. 2)

| Warstwa     | Technologia | Uzasadnienie (ADR) |
| ----------- | ----------- | ------------------ |
| Frontend    |             |                    |
| Backend     |             |                    |
| Baza danych |             |                    |
| Testy       |             |                    |

## 5.7. Decyzje architektoniczne

Lista ADR w katalogu [adr/](adr/):

| ADR                              | Tytuł                       | Status |
| -------------------------------- | --------------------------- | ------ |
| [ADR-0000](adr/0000-wzor-adr.md) | Wzór (nie usuwać, kopiować) | wzór   |
| ADR-0001                         | [pierwsza decyzja zespołu]  |        |

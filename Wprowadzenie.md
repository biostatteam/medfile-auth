[Medfile Auth Service API](./README.md) / Wprowadzenie

# Wprowadzenie

## Kiedy użyć tej usługi

- Użytkownicy pracują w Państwa systemie (np. CRM) i mają otwierać Medfile bez dodatkowego logowania, w nowej karcie albo w ramce IFRAME.
- Mają Państwo własny system logowania (np. LDAP) i nie chcą używać formularza logowania Medfile.
- Integrują się Państwo z [Medfile API (FHIR)](https://github.com/biostatteam/medfile-api) i potrzebują tokenu dostępu.

## Słownik pojęć

| Pojęcie | Znaczenie |
|---|---|
| **Auth Service** | Serwer autoryzacji Medfile. Sprawdza master token i wydaje child token. |
| **Master token** | Token JWT, który tworzy i podpisuje Państwa system swoim kluczem prywatnym. |
| **Child token** | Token JWT o krótkiej ważności, wydany przez Auth Service. Otwiera aplikację Medfile albo daje dostęp do Medfile API (FHIR). |
| **UUID konta** | Identyfikator konta w Medfile. Jest jednocześnie identyfikatorem użytkownika, który jest właścicielem konta. |
| **UUID użytkownika** | Identyfikator pracownika na koncie. Każdy pracownik ma własny. |

W przykładach używamy oznaczeń:

| Oznaczenie | Znaczenie |
|---|---|
| `<authDomain>` | domena Auth Service |
| `<appDomain>` | domena aplikacji Medfile, w której pracują użytkownicy |

Adresy podajemy osobno dla środowiska testowego i produkcyjnego. Adres produkcyjny Auth Service jest widoczny w Medfile w Centrum zarządzania API.

## Jak to działa

```
┌────────────────┐         ┌──────────────┐         ┌─────────┐
│ Państwa system │         │ Auth Service │         │ Medfile │
└───────┬────────┘         └──────┬───────┘         └────┬────┘
        │ 1. master token         │                      │
        │────────────────────────>│                      │
        │ 2. child token          │                      │
        │<────────────────────────│                      │
        │                                                │
        │ 3. przeglądarka użytkownika otwiera link       │
        │    z child tokenem                             │
        │───────────────────────────────────────────────>│
        │ 4. użytkownik jest zalogowany                  │
        │<───────────────────────────────────────────────│
```

Klucz publiczny wgrywa się do Medfile jeden raz. Kroki 1–4 powtarzają się przy każdym otwarciu Medfile.

## Jak uzyskać dostęp

**Środowisko testowe.** Proszę wysłać wiadomość na adres integracja@medfile.pl z nazwą i adresem podmiotu oraz adresami e-mail osób do kontaktu. Na środowisku testowym wolno używać wyłącznie fikcyjnych danych.

**Środowisko produkcyjne.** Potrzebne są:

- aktywna usługa **Auth Service API** na koncie Medfile. Usługę można kupić w Marketplace (pod nazwą „API FHIR Własna autoryzacja”) albo poprosić o jej włączenie pod adresem integracja@medfile.pl,
- stały adres IP, z którego Państwa serwer łączy się z Auth Service. Adresy IP proszę przesłać na integracja@medfile.pl.

## Klucz publiczny

### 1. Wygeneruj parę kluczy RSA

```bash
openssl genpkey -algorithm RSA -out private_key.pem -pkeyopt rsa_keygen_bits:2048
openssl rsa -pubout -in private_key.pem -out public_key.pem
```

Można też użyć klucza 4096 bitów.

Klucz prywatny (`private_key.pem`) musi pozostać na Państwa serwerze. Kto go ma, może zalogować się do Medfile jako dowolny użytkownik konta. Nie należy go nikomu przesyłać, także zespołowi Medfile, ani umieszczać w kodzie strony lub aplikacji mobilnej.

### 2. Wgraj klucz publiczny do Medfile

1. Zaloguj się do Medfile jako właściciel konta. Pracownicy nie widzą tego ekranu.
2. Przejdź do **Moje konto > Centrum zarządzania API**, zakładka **API do zarządzania danymi w Medfile**.
3. W sekcji **Plik klucza publicznego** wgraj plik `public_key.pem`.
4. W sekcji **Ważne informacje** odczytaj UUID konta. Będzie potrzebny w master tokenie.

Aby wymienić klucz, usuń obecny i wgraj nowy. Tokeny podpisane starym kluczem prywatnym przestaną być przyjmowane.

Następny krok: [Tokeny](./Tokeny.md).

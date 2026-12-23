[Medfile Auth Service API](./README.md) / Tokeny

# Tokeny

## Master token

Master token to JWT podpisany Państwa kluczem prywatnym algorytmem RS256. Należy go tworzyć na serwerze, nigdy w przeglądarce.

Nagłówek:

```json
{
  "typ": "JWT",
  "alg": "RS256"
}
```

Treść (przykład dla logowania do Medfile):

```json
{
  "iss": "<UUID konta>",
  "aud": "<authDomain>/api/auth/v1/token",
  "sub": "login::<UUID użytkownika>::<appDomain>",
  "iat": 1798016400,
  "exp": 1798018200
}
```

Wszystkie pola są wymagane.

| Pole | Wartość |
|---|---|
| `iss` | UUID konta, na które wgrano klucz publiczny. |
| `aud` | Adres, pod który wysyłany jest token, **bez** `https://`. |
| `sub` | Trzy części rozdzielone znakami `::`: słowo `login`, UUID użytkownika i domena systemu docelowego **bez** `https://`. |
| `iat` | Czas utworzenia tokenu, Unix timestamp w sekundach. |
| `exp` | Czas wygaśnięcia tokenu, Unix timestamp w sekundach. Zalecamy krótki czas, np. 30 minut od `iat`. |

### Kogo loguje token

UUID użytkownika w polu `sub` wskazuje osobę, która zostanie zalogowana. Musi to być właściciel albo pracownik konta podanego w `iss`. Dla właściciela jest to ten sam UUID, co UUID konta. UUID pracownika jest widoczny w Medfile w linku do otwartego zasobu.

### Do jakiego systemu

| Cel | Domena w `sub` |
|---|---|
| [Logowanie do aplikacji Medfile](./Logowanie-do-Medfile.md) | domena aplikacji Medfile (`<appDomain>`) |
| [Medfile API (FHIR)](https://github.com/biostatteam/medfile-api/blob/master/docs/Specyfikacja-Medfile-Auth-Service.md) | domena Medfile API (FHIR) |

Child token działa tylko w systemie, którego domenę podano w `sub`. Do logowania i do Medfile API (FHIR) potrzebne są dwa osobne tokeny.

## Child token

Master token należy wysłać do Auth Service:

```bash
curl "https://<authDomain>/api/auth/v1/token" \
  -H "Authorization: Bearer <master token>"
```

Odpowiedzią jest child token zapisany jako tekst JSON, czyli w cudzysłowie:

```json
"eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9..."
```

Przed użyciem odpowiedź trzeba zdekodować (np. `json_decode` w PHP, `JSON.parse` w JavaScript), żeby cudzysłów nie trafił do linku.

**Child token jest ważny 2 minuty.** Należy pobierać go tuż przed użyciem i nie zapisywać na później. Tokenu nie wolno zmieniać, bo jest podpisany przez Auth Service.

## Kody odpowiedzi

| Kod | Znaczenie |
|---|---|
| `200` | Token wydany. |
| `401` | Master token odrzucony. Odpowiedź nie podaje przyczyny, lista najczęstszych jest poniżej. |
| `404` | Błędny adres żądania. |
| `422` | Inny błąd. Jeśli się powtarza, prosimy o kontakt: integracja@medfile.pl. |

### Najczęstsze przyczyny odpowiedzi 401

- W `aud` albo w domenie w `sub` jest `https://` lub ukośnik na końcu.
- `aud` nie zgadza się z adresem, pod który wysłano żądanie, np. dotyczy innego środowiska.
- Klucz publiczny nie jest wgrany albo pochodzi z innej pary niż klucz prywatny użyty do podpisu.
- `iss` nie jest identyfikatorem konta, na które wgrano klucz.
- Token wygasł albo zegar serwera jest źle ustawiony. Dopuszczalna różnica czasu to 30 sekund.
- `iat` lub `exp` podano w milisekundach zamiast w sekundach.
- Brakuje nagłówka `Authorization: Bearer`.

[Medfile Auth Service API](./README.md) / Logowanie do Medfile

# Logowanie do Medfile

Najpierw [wgraj klucz publiczny](./Wprowadzenie.md#klucz-publiczny) i sprawdź, czy Państwa serwer potrafi pobrać [child token](./Tokeny.md#child-token).

## Link logujący

Child token z domeną aplikacji Medfile w polu `sub` należy dołączyć do linku:

```
https://<appDomain>/login/jwt?token=<child token>
```

Po otwarciu linku użytkownik jest zalogowany i widzi stronę główną Medfile.

Aby od razu otworzyć konkretny ekran, dodaj parametr `redirect` z jego nazwą, bez domeny i bez ukośnika na początku. Przykład dla kalendarza:

```
https://<appDomain>/login/jwt?token=<child token>&redirect=calendar
```

### Zalecany przebieg

1. Użytkownik klika „Otwórz Medfile” w Państwa systemie.
2. Państwa serwer sprawdza, kto jest zalogowany, i tworzy master token z UUID tego użytkownika.
3. Serwer pobiera child token z Auth Service.
4. Serwer przekierowuje przeglądarkę na link logujący.

Token jest ważny 2 minuty, dlatego nie należy umieszczać gotowego linku na stronie z wyprzedzeniem. Przycisk powinien prowadzić do adresu na Państwa serwerze, który wykona kroki 2–4.

## O czym trzeba pamiętać

- **Link loguje bez hasła.** Do końca ważności tokenu może go użyć każdy, kto go zna. Nie należy wysyłać go e-mailem ani zapisywać w logach.
- **Za sprawdzenie użytkownika odpowiada Państwa system.** Medfile loguje osobę wskazaną w tokenie.
- **Zmiana użytkownika wymaga wylogowania.** Jeśli w tej samej przeglądarce ktoś jest już zalogowany do Medfile, link nie przełączy go na innego użytkownika. Najpierw trzeba wylogować się z Medfile.
- **Ograniczenia konta nadal działają.** Link nie zaloguje użytkownika zablokowanego, nieaktywowanego ani łączącego się z adresu IP, którego nie dopuszczają ustawienia jego konta.

Gdy logowanie się nie uda, użytkownik zobaczy komunikat z przyczyną, np. o nieprawidłowym tokenie albo zablokowanym koncie.

## Medfile w ramce IFRAME

Medfile można wyświetlić wewnątrz własnego programu. Adresem ramki powinien być adres na Państwa serwerze, który przekierowuje na link logujący:

```html
<iframe src="/otworz-medfile" width="100%" height="900" title="Medfile"></iframe>
```

Medfile utrzymuje zalogowanie w pliku cookie. W ramce jest to plik cookie innej domeny, a część przeglądarek domyślnie takie pliki blokuje. Jeśli mimo poprawnego tokenu w ramce pojawia się ekran logowania, trzeba zezwolić na pliki cookie dla domeny Medfile albo otwierać Medfile w nowej karcie.

## Przykład w PHP

Skrypt na Państwa serwerze, do którego prowadzi przycisk „Otwórz Medfile”. Wymaga PHP 8.2 lub nowszego z rozszerzeniem `curl` oraz biblioteki `lcobucci/jwt` (`composer require lcobucci/jwt`).

```php
<?php

require 'vendor/autoload.php';

use Lcobucci\JWT\Encoding\ChainedFormatter;
use Lcobucci\JWT\Encoding\JoseEncoder;
use Lcobucci\JWT\Signer\Key\InMemory;
use Lcobucci\JWT\Signer\Rsa\Sha256;
use Lcobucci\JWT\Token\Builder;

$authDomain = '<authDomain>';
$appDomain = '<appDomain>';
$accountUuid = '<UUID konta>';

// UUID użytkownika Medfile przypisany do osoby zalogowanej w Państwa systemie
$userUuid = '<UUID użytkownika>';

// 1. Master token
$now = new DateTimeImmutable();
$masterToken = (new Builder(new JoseEncoder(), ChainedFormatter::withUnixTimestampDates()))
    ->issuedBy($accountUuid)
    ->permittedFor("{$authDomain}/api/auth/v1/token")
    ->relatedTo("login::{$userUuid}::{$appDomain}")
    ->issuedAt($now)
    ->expiresAt($now->modify('+30 minutes'))
    ->getToken(new Sha256(), InMemory::file('/bezpieczny/katalog/private_key.pem'))
    ->toString();

// 2. Child token
$curl = curl_init("https://{$authDomain}/api/auth/v1/token");
curl_setopt_array($curl, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT => 10,
    CURLOPT_HTTPHEADER => ["Authorization: Bearer {$masterToken}"],
]);
$response = curl_exec($curl);
$status = curl_getinfo($curl, CURLINFO_RESPONSE_CODE);

if ($response === false || $status !== 200) {
    http_response_code(502);
    exit('Nie udało się otworzyć Medfile. Spróbuj ponownie.');
}

$childToken = json_decode($response, true, flags: JSON_THROW_ON_ERROR);

// 3. Przekierowanie do Medfile
header('Cache-Control: no-store');
header("Location: https://{$appDomain}/login/jwt?" . http_build_query([
    'token' => $childToken,
    'redirect' => 'calendar',
]));
```

## Lista kontrolna

1. Klucz publiczny jest wgrany na konto, którego UUID jest w `iss`.
2. `aud` i domena w `sub` są bez `https://`.
3. Domena w `sub` to domena aplikacji Medfile, a nie Medfile API (FHIR).
4. UUID w `sub` należy do użytkownika tego samego konta.
5. Do linku trafia child token, a nie master token, bez cudzysłowu.
6. Link jest otwierany w ciągu 2 minut od pobrania tokenu.

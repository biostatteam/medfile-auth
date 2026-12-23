[Medfile API Index](https://github.com/biostatteam/medfile-api-index) / Medfile Auth Service API

# Medfile Auth Service API

Usługa pozwala otworzyć aplikację Medfile użytkownikowi, który jest już zalogowany w Państwa systemie (np. CRM), bez ponownego wpisywania loginu i hasła. Ta sama usługa wydaje tokeny dostępu do [Medfile API (FHIR)](https://github.com/biostatteam/medfile-api).

Kontakt: integracja@medfile.pl

## Spis treści

1. [Wprowadzenie](./Wprowadzenie.md)
   1. [Jak to działa](./Wprowadzenie.md#jak-to-działa)
   2. [Jak uzyskać dostęp](./Wprowadzenie.md#jak-uzyskać-dostęp)
   3. [Klucz publiczny](./Wprowadzenie.md#klucz-publiczny)
2. [Tokeny](./Tokeny.md)
   1. [Master token](./Tokeny.md#master-token)
   2. [Child token](./Tokeny.md#child-token)
   3. [Kody odpowiedzi i najczęstsze błędy](./Tokeny.md#kody-odpowiedzi)
3. [Logowanie do Medfile](./Logowanie-do-Medfile.md)
   1. [Link logujący](./Logowanie-do-Medfile.md#link-logujący)
   2. [Medfile w ramce IFRAME](./Logowanie-do-Medfile.md#medfile-w-ramce-iframe)
   3. [Przykład w PHP](./Logowanie-do-Medfile.md#przykład-w-php)
4. [Dostęp do Medfile API (FHIR)](https://github.com/biostatteam/medfile-api/blob/master/docs/Specyfikacja-Medfile-Auth-Service.md)

# Jak używać Composera w projekcie

## Podstawowe komendy Composera

1. Instalacja zależności: composer install
2. Dodawanie nowej zależności:
composer require vendor/package
3. Aktualizacja zależności:
composer update
4. Usuwanie zależności:
composer remove vendor/package
## Plik composer.json

Plik `composer.json` w głównym katalogu projektu definiuje zależności projektu i inne ustawienia. Przykład:

```json
{
 "name": "laravel/laravel",
 "type": "project",
 "description": "The Laravel Framework.",
 "require": {
     "php": "^7.3|^8.0",
     "laravel/framework": "^8.75",
     "phpmailer/phpmailer": "^6.5"
 },
 "require-dev": {
     "facade/ignition": "^2.5",
     "fakerphp/faker": "^1.9.1",
     "laravel/sail": "^1.0.1",
     "mockery/mockery": "^1.4.4",
     "nunomaduro/collision": "^5.10",
     "phpunit/phpunit": "^9.5.10"
 },
 "autoload": {
     "psr-4": {
         "App\\": "app/",
         "Database\\Factories\\": "database/factories/",
         "Database\\Seeders\\": "database/seeders/"
     }
 }
}
Zarządzanie wersjami pakietów
Composer używa operatorów porównania do określenia zakresu wersji pakietów:

Dokładna wersja: 1.0.2
Zakres wersji: >=1.0 >=1.0 <2.0 >=1.0 <1.1 || >=1.2
Znak tyldy: ~1.2 (dowolna wersja od 1.2 do <2.0)
Znak daszka: ^1.2.3 (dowolna wersja od 1.2.3 do <2.0.0)
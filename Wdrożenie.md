# Wdrożenie aplikacji

## Na dedykowanym serwerze

1. Sklonuj repozytorium na serwer
2. Zainstaluj zależności: `composer install --no-dev`
3. Skopiuj `.env.example` do `.env` i skonfiguruj
4. Wygeneruj klucz aplikacji: `php artisan key:generate`
5. Uruchom migracje: `php artisan migrate`
6. Skonfiguruj serwer web (Apache/Nginx) do obsługi aplikacji Laravel
7. Ustaw odpowiednie uprawnienia dla katalogów `storage` i `bootstrap/cache`

## Na hostingu współdzielonym

1. Przygotuj aplikację lokalnie (instalacja zależności, kompilacja assetów)
2. Wgraj pliki na serwer przez FTP (bez katalogu `vendor` jeśli hosting oferuje Composer)
3. Utwórz plik `.env` na serwerze i skonfiguruj
4. Jeśli hosting oferuje dostęp do CLI, wykonaj kroki 4-5 z wdrożenia na dedykowanym serwerze
5. Jeśli nie masz dostępu do CLI, ręcznie zaimportuj strukturę bazy danych

## Optymalizacja dla środowiska produkcyjnego

1. Skonfiguruj pamięć podręczną: `php artisan config:cache`
2. Skompiluj widoki Blade: `php artisan view:cache`
3. Zoptymalizuj autoloader: `composer install --optimize-autoloader --no-dev`

Pamiętaj o regularnym tworzeniu kopii zapasowych i monitorowaniu działania aplikacji w środowisku produkcyjnym.
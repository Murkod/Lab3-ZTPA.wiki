

```markdown
# Autoloading w Composer

Autoloading to mechanizm, który automatycznie ładuje klasy PHP bez konieczności ręcznego includowania każdego pliku.

## Konfiguracja autoloadingu

W pliku `composer.json`:

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "app/"
        },
        "files": [
            "app/helpers.php"
        ]
    }
}
Typy autoloadingu

PSR-4: Mapuje przestrzenie nazw na ścieżki katalogów.
Classmap: Skanuje określone katalogi w poszukiwaniu klas.
Files: Zawsze ładuje określone pliki.

Generowanie pliku autoload
Po zmianie konfiguracji autoloadingu, należy wygenerować nowy plik autoload:
Copycomposer dump-autoload
Używanie autoloadera
W pliku public/index.php:
phpCopyrequire __DIR__.'/../vendor/autoload.php';
To ładuje autoloader Composera, który następnie obsługuje automatyczne ładowanie klas w całej aplikacji.

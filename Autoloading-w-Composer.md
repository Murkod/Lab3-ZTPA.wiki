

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
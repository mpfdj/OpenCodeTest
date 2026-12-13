# Projectrichtlijnen (Vanilla PHP & JavaScript)

## Algemeen
- Geef uitleg en antwoorden in het Nederlands; schrijf code, variabelen en functienamen in het Engels.
- Wijzig alleen code die direct nodig is voor de gevraagde taak.

## Vanilla PHP
- Gebruik pure PHP 8.2+ zonder externe frameworks of libraries (tenzij expliciet gevraagd).
- Zet bovenaan elk PHP-bestand `declare(strict_types=1);` en gebruik strikte parameter- en return-types.
- Gebruik altijd **PDO met prepared statements** voor database-queries (nooit `mysqli_*` of directe variabelen in SQL).
- Bescherm HTML-output altijd tegen XSS met `htmlspecialchars($waarde, ENT_QUOTES, 'UTF-8')`.
- Controleer aangepaste PHP-bestanden op syntaxfouten met `php -l`.

## Vanilla JavaScript
- Gebruik moderne ES6+ syntax (`const`/`let`, arrow functions, `async`/`await`, `fetch()`).
- Gebruik uitsluitend standaard browser-API's (`querySelector`, `addEventListener`, `classList`); introduceer **geen** jQuery, React, npm-packages of build-tools.
- Gebruik `textContent` in plaats van `innerHTML` bij het tonen van gebruikersinvoer om XSS te voorkomen.

## Git
- Controleer altijd `git status` en `git diff` voordat je een commit voorstelt.
- Gebruik duidelijke Conventional Commits in het Nederlands of Engels (bijv. `feat:`, `fix:`, `refactor:`).

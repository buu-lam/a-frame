# Changelog

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/).

Le numéro **majeur** est la version **minimale de PHP** supportée (voir « Versioning » dans le README) :
`74.x` = PHP 7.4+, `80.x` = PHP 8.0+, `82.x` = PHP 8.2+ (testé 8.2 à 8.4).

## [82.0.0] - 2026-12-15

### Changé
- **PHP minimum : 8.2** (`^8.2`), testé sur 8.2, 8.3 et 8.4 (matrice CI).
- Développement : PHPUnit 11 et dépendances de test résolues pour PHP 8.2.

### Corrigé
- Tests de `glob` / `mkdir` : séparateur de répertoire manquant dans le chemin temporaire (échec sous Linux).

### Documenté
- README : exemples d'utilisation (`Str`, `Arr`, `Num`, `Variable`, conteneur DI, requêtes, fonctions impures) et règle de versionnement.

## [80.0.0] - série PHP 8.0+ (branche `php8.0`)

Reprend le code de 2024 (janvier à novembre), qui nécessite PHP 8.0 (type `mixed`, `str_contains`, etc.)
alors que `composer.json` annonçait à tort `>=7.4` :
- `Arr` : `ArrayAccess`, `IteratorAggregate`, tris (`sort`, `ksort`, `usort`…), `slice`, `find`, `chunk` / `unchunk`.
- `Str` : `length`, `copyTo` / `copyToDir`, `glob`, `fileSize`, `pregReplaceCallbacks`, `pregPick`.
- `Variable` : `register`, `apply`, `run`; raccourcis `str()`, `arr()`, `num()`; plugins.
- **PHP minimum : 8.0** déclaré correctement dans `composer.json`.

## [74.x] - série PHP 7.4+ (branche `php7.4`)

- **74.2.0** : `Arr::merge` / `mergeRecursive` / `replace`, utilitaires fichier, `withExtension`, `printR`, `_()` accepte `null`.
- **74.1.0** : `Str` : `trim`, `base64`, fonctions de fichier et de recherche (`preg*`, `replace`), tests unitaires.
- **74.0.0** : types `Variable`, `Str`, `Arr`, `Num`, conteneurs DI, wrappers de requête (`Get`, `Post`, `Cookie`, `Server`, `Session`), `System\Raw\*`.

Avant : `v3.0.0-alpha` (2022).

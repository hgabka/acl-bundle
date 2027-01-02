# hgabka/acl-bundle

A Symfony `AclBundle` saját fork-ja (`symfony/acl-bundle` helyettesítője: a `composer.json` `replace` mezője miatt a két csomag nem telepíthető egyszerre). A bundle a [`symfony/security-acl`](https://github.com/hgabka/security-acl) könyvtárat köti be Symfonyba, és objektum-szintű jogosultságkezelést (ACL) ad: ezzel adott domain objektumokhoz lehet hozzáférést rendelni felhasználókhoz vagy szerepekhez.

A fork célja a Symfony 7/8 és PHP 8.4+ kompatibilitás (`symfony/*` ^7.0|^8.1, `symfony/security-acl` ^7.1|^8.0). A névtér változatlanul `Symfony\Bundle\AclBundle`, így a `hgabka/utils-bundle` ACL funkciói (`AclHelper`, `AclVoter`, `hgabka:acl:*` parancsok) ugyanezt a névteret használják.

## Telepítés

```bash
composer require hgabka/acl-bundle
```

```php
// config/bundles.php
Symfony\Bundle\AclBundle\AclBundle::class => ['all' => true],
```

### Repók

A hgabka csomagok nem szerepelnek a Packagiten, ezért a projekt `composer.json`-jában fel kell venni a repóikat (a függőségek saját `repositories` mezőjét a Composer nem olvassa). A repók nyilvánosak, az `https` url-ekhez nem kell SSH kulcs. Aki GitHub SSH kulccsal dolgozik, használhatja a `git@github.com:hgabka/<név>.git` url-eket is. Kulcs nélkül az anonim GitHub API kérés-limit (60/óra) miatt a Composer előbb-utóbb tokent kérhet.

```json
"repositories": [
    {"type": "vcs", "url": "https://github.com/hgabka/acl-bundle.git"},
    {"type": "vcs", "url": "https://github.com/hgabka/security-acl.git"}
]
```

## Konfiguráció

```yaml
# config/packages/security.yaml
security:
    acl:
        connection: default        # a doctrine.dbal alatt beállított kapcsolat neve
```

Elérhető további beállítások: `cache` (`id` *vagy* `pool`, `prefix` – alapértelmezés `sf_acl_`), `provider`, `tables`, stb. (a `Configuration` osztály tartalmazza).

## Parancsok

| Parancs | Leírás |
|---|---|
| `acl:init` | az ACL táblák létrehozása az adatbázisban |
| `acl:set` | jogosultságok beállítása: `bin/console acl:set VIEW "App\Entity\Post:1" --user=jane --role=ROLE_ADMIN [--class-scope]` |

A Doctrine ORM-mel való használathoz az `AclSchemaListener` az ACL séma részeit a schema generálásba (`doctrine:schema:*`, migrációk) is beleteszi.

## Dokumentáció

Az ACL működéséről és használatáról: [src/Resources/doc/index.rst](src/Resources/doc/index.rst).

## Tesztek

```bash
composer install
./vendor/bin/simple-phpunit
```

## 8.10.0

- Kódkarbantartás: típusok és docblockok, PHPStan 5-7. szint hibamentes.

## 8.1.0: PHP 8.4 és típusos property-k

- Minimum PHP 8.4.
- Az osztályok property-i natív típust kaptak (ahol a kód ezt megengedi), a konstruktorban csak értékül adott paraméterek konstruktor-promóciót.
- BC: ha egy osztály felülír egy ilyen property-t, a felülíró deklarációnak ugyanazt a típust kell viselnie (a PHP property-típusok invariánsak).

## Licenc

MIT

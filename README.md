a-frame
=======

A-Frame is a library aimed to get based on php projects source code more readable and testable.
- Wrapping primary types Classes in order to (inspired by JS primary types) 
- Wrapping impure functions Classes in order to mock

Requires PHP 8.2+.

## Installation

```bash
composer require buu-lam/a-frame
```

## Primary types

The helper `Af\_()` wraps a value into the matching type (`Str`, `Arr`, `Num`, or the generic `Variable`).
`Af\str()`, `Af\arr()` and `Af\num()` build a given type directly.

```php
use function Af\_;
use function Af\str;
use function Af\arr;
use function Af\num;

_('hello');        // Af\Type\Str
_([1, 2, 3]);      // Af\Type\Arr
_(3.14);           // Af\Type\Num
_(new stdClass);   // Af\Type\Variable
```

Call `->get()` (or invoke the object: `$x()`) to get the raw value back.
Most methods return a **new** object, the original one is left untouched, so calls can be chained.

### Optional global shortcut

```php
useAfUnderscore();     // declares a global _() function

echo _('hello')->ucase();   // HELLO
```

### Str

```php
$s = str('  hello world  ');

echo $s->trim()->capitalize();              // Hello World
echo $s->trim()->ucase()->prefix('>> ');    // >> HELLO WORLD
echo str('42')->numPad(5);                  // 00042
echo str('Report')->withExtension('pdf');   // Report.pdf
echo str('a/b/c.txt')->basename();          // c.txt

str('hello')->startsWith('he');             // true
str('hello')->contains('ell');              // true
str('hello')->length();                     // 5
str('hello')->left(2);                      // he
str('hello')->right(3);                     // llo

echo str('a-b-c')->replace('-', '+');                   // a+b+c
echo str('a-b-c')->replace(['a' => '1', 'c' => '3']);   // 1-b-3
echo str('order #1234')->pregPick('~\d+~');             // 1234

$parts = str('a,b,c')->explode(',');   // Af\Type\Arr
echo str('hello')->base64Encode();     // aGVsbG8=
```

Strings can also be used as file paths:

```php
$file = str('/tmp/demo.txt');
$file->putContent('hello');
$file->appendContent(' world');

$file->isAFile();                  // true
echo $file->getContent();          // hello world
echo $file->dirname();             // /tmp
echo $file->fileSize();            // 11
```

And as dates:

```php
echo str('2024-01-31')->date('d/m/Y');      // 31/01/2024
echo str('2024-01-31')->date('Y-m-d')->interval('+1 day');   // 2024-02-01
```

### Arr

```php
$a = arr([3, 1, 2, 3]);

echo $a->unique()->sort()->join(', ');      // 1, 2, 3
echo $a->count();                           // 4
echo $a->min() . '-' . $a->max();           // 1-3

$a->map(fn($n) => $n * 2)->get();           // [6, 2, 4, 6]
$a->filter(fn($n) => $n > 1)->values()->get();   // [3, 2, 3]
$a->find(fn($n) => $n > 2);                 // 3
$a->hasValue(2);                            // true
$a->slice(1, 2)->get();                     // [1, 2]

$a[] = 4;                                   // ArrayAccess
foreach ($a as $n) { /* IteratorAggregate */ }

$user = arr(['name' => 'Ann', 'age' => 30, 'city' => 'Lyon']);
$user->cherryPick('name', 'city')->get();   // ['name' => 'Ann', 'city' => 'Lyon']
$user->keys()->get();                       // ['name', 'age', 'city']
$user->ensureHasKeys('name', 'age');        // throws Af\Type\Exception if a key is missing
$user->merge(['age' => 31])->get();         // age is now 31

arr([1, 2, 3, 4, 5])->chunk(2);             // Arr of Arr: [1,2] [3,4] [5]
```

Note that `sort()`, `push()`, `pop()`, `shift()`, `unshift()` and `forEach()` modify the object in place.

### Num

```php
echo num(3.14159)->round(2);     // 3.14
echo num(7)->numPad(3);          // 007
num(5)->isGt(3);                 // true
num(5)->isIn([1, 5, 9]);         // true
```

### Variable (common to all types)

```php
_(5)->isNumeric();                       // true
_('a')->isIdenticalTo('a');              // true
_(['a' => 1])->jsonEncode();             // Str: {"a":1}
_('{"a":1}')->jsonDecode(true);          // ['a' => 1]
_(null)->isNull();                       // true

// apply a callback to the wrapped object
_('hello')->apply(fn($s) => strlen($s->get()));   // 5
```

### Extending types at runtime

```php
$s = str('x');
$s->register('shout', function ($suffix = '!') {
    return $this->ucase()->append($suffix);
});

echo str('hello')->shout();     // HELLO!
```

Registered callbacks are shared by all instances of the same class hierarchy and are bound to the instance (`$this`).

## Dependency injection container

`Af\DI\Container` implements the PSR-11 `ContainerInterface`. Each service is a method of your container.

```php
use Af\DI\Fast;

/**
 * @property PDO $db
 */
class MyContainer extends Fast {

    public function db() {
        return new PDO('sqlite::memory:');
    }
}

$c = new MyContainer();

$c->has('db');      // true
$c->get('db');      // calls db() each time
$c->db;             // calls db() once, then caches the result in a property
$c->get('nope');    // throws Af\DI\NotFoundException
```

`Af\DI\Proxy` wraps any PSR-11 container and adds the cached property access (`$proxy->db`).

## Request wrappers

`Af\Request\Get`, `Post`, `Cookie`, `Server` and `Session` wrap the PHP superglobals in objects that can be injected and replaced by test doubles.

```php
use Af\Request\Get;

$get = new Get(['page' => '2']);   // or: $get = new Get(); $get->bind($_GET);

$get->page;              // '2'
$get['page'];            // '2' (ArrayAccess)
isset($get->limit);      // false
$get->limit;             // null
$get->page = '3';        // throws Af\Request\Exception (read-only by default)
```

`Server` also offers helpers such as `referer()` and `ip()`, and reads keys case-insensitively (`$server->request_method`).

## Wrapping impure functions

`Af\System\Raw\*` classes (`Date`, `File`, `Session`) are thin wrappers around PHP impure functions. Depend on them rather than on the functions directly, and replace them with mocks in your tests.

```php
use Af\System\Raw\Date;

class Greeter {
    public function __construct(private Date $clock) {}

    public function greet(): string {
        return $this->clock->date('H') < 12 ? 'Good morning' : 'Good afternoon';
    }
}

// in a test (PHPUnit / Prophecy)
$clock = $this->createStub(Date::class);
$clock->method('date')->willReturn('09');
$this->assertSame('Good morning', (new Greeter($clock))->greet());
```

## Versioning

Le numéro **majeur** correspond à la **version minimale de PHP** supportée :

| Série | PHP | Branche |
|---|---|---|
| `82.x` | 8.2 à 8.4 | `php8.2-4` / `master` |
| `80.x` | 8.0+ | `php8.0` |
| `74.x` | 7.4+ | `php7.4` |

- Relever le PHP minimum = nouveau majeur (`82.x` devient `84.0.0` quand 8.4 devient le minimum).
- Nouvelle fonctionnalité compatible = mineur ; correction = correctif.
- Une rupture d'API sans changement de PHP minimum est évitée : on déprécie d'abord, on supprime au prochain majeur.

```bash
composer require buu-lam/a-frame:^82.0
```

Voir [CHANGELOG.md](CHANGELOG.md).

## Tests

```bash
vendor/bin/codecept run unit
```

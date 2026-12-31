kw_autoload
================

![Build Status](https://github.com/alex-kalanis/kw_autoload/actions/workflows/code_checks.yml/badge.svg)
[![Minimum PHP Version](https://img.shields.io/badge/php-%3E%3D%207.4-8892BF.svg)](https://php.net/)
[![License](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

Personal autoloader for KWCMS. Far simplified than Composer. But with tests. No need
for remote CLI. Basic variant contains no cache. But you can use supplied cache or
write your own.

Only thing this cannot use is your own functions directly in files - everything must
be packed in classes. You just did not find them. This is the issue with PHP core,
not your code.

Installation
------------

Copy whole project into your vendor dir and copy things from ```example/_bootstrap.php```
to your bootstrap. Beware, there are two version of configuration. You must select what
exactly you want!

Set up things manually is also possible. Just copy content of directory `src/` into
path in your new `vendor/` directory which you'll use to simulate the usual Composer
structure. The best path is usually `vendor/kalanis/kw_autoload/`. Then make bootstrap
file which will include necessary settings and links Autoloader itself. Or use the
current one in your project. But the following content shall be somewhere in the
beginning of the file.

```php
<?php

define('ROOT', dirname(__DIR__, 3));

require_once implode(DIRECTORY_SEPARATOR, [ROOT, 'vendor', 'kalanis', 'kw_autoload', 'Autoload.php']);

# set autoloader to get newly introduced files in namespaces
# set paths
kalanis\kw_autoload\Autoload::setBasePath(ROOT);
// maybe looks like magic, but it is not
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%3$s%1$s%4$s%1$sphp-src%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%3$s%1$s%4$s%1$ssrc%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%3$s%1$s%4$s%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%3$s%1$s%4$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%4$s%1$sphp-src%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%4$s%1$ssrc%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%4$s%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$svendor%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$swww%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$swww%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$s%4$s%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$s%5$s%1$s%6$s');
kalanis\kw_autoload\Autoload::addPath('%2$s%1$s%6$s');
spl_autoload_register('\kalanis\kw_autoload\Autoload::autoloading');
```

Then if the file is new one connect that file into each file which is called from the
webserver.

In that file you can also set the other things too. You'll see later.

Setting
-------

### Paths

Paths are set from external source - not inside as you're probably used to know. So
you must define your file structure and say that to autoloader in form of masks with
defined properties. Loader doesn't want to make full lookup through hierarchy each
time the file is need. That consume too many resources.

The mask is formatted in _sprintf()_ format and has following params:
 * %1$s - directory separator by your OS
 * %2$s - path to project, set by _Autoload::setBasePath()_, usually __ DIR __ in root
 * %3$s - submodule vendor
 * %4$s - project name
 * %5$s - module name
 * %6$s - the rest of path / class file name

So in the case of building own paths remember to set always the latest - the path will
always contain the rest of that, after that is added module name, after that project
name and after that submodule vendor name. These movements are necessary to be able to
determine where the heck is stable dir like ```php-src/```. And not everytime is on
desired place.

### Add/Change paths on-the-fly

The setting path by mask allows to add another paths on-the-fly. So if there is
something unusual in path creation, it's possible to add that after bootstrap time.
Main example is where the files are in ```_vendor/_src/path``` (with underscores), but
autoloader is set to ```vendor/src/path``` (without underscore).

### How to add other packages usually working with Composer?

Simply - respect namespacing inside these packages. That means you will create their
directories manually inside `vendor/` directory in accordance with the namespaces
in the packages. So if the namespace is `ThisPackage` then make path `vendor/ThisPackage/`
and put everything from source there. With correct settings you can even just copy
package's `src/` directory there - and it will be found. Example case might look like
`vendor/ThisPackage/src/...` . Or namespace also contains a maintainer (like in case
with my own packager). Then the path is something like `vendor/kalanis/kw_*/...`.
I tested it with Predis, Smarty, even PSR packages. It works well.

### Help! My class cannot be found!

For this situation there is intentionally left commented-out `var_dump` calls. Check
if your class is in path your namespace defines and the path is known to Autoloader.
Usually it is just about missed transformation of namespaces into real paths. The
autoloader expects more parts of path - root dir, vendor dir, maintainer dir, project
dir, source dir, namespace path and finally the class itself. So the usual solution
is to add another transformation path into bootstrap.

### What cannot be autoloaded:

Things that php itself cannot autoload - standalone files with functions when there
is no class which can hook that file. There you must return to `include ROOT/...`.

Dependency Injector
-------------------

This package also contains Dependency Injection class. It's great when you need modern
php, but you're limited by current byzantine codebase and environment. I personally
met that more times than I like. So I made this injector to go around that specific
problem. The usage is simple.

```php
use kalanis\kw_autoload\DependencyInjection;

# in bootstrap after definition: add DI class itself - not need on every project
DependencyInjection::getInstance()->addClassRep(DependencyInjection::getInstance());

$redis = new Predis\Client('tcp://127.0.0.1:6379');

# add redis to DI
DependencyInjection::getInstance()->addClassRep($redis);

# set variable which will be used to catch
DependencyInjection::getInstance()->addGlobalAdditionalParams([
    'cacheSystem' => Services\Cache\Redis::class,
]);
# 'cacheSystem' is defined as variable key in constructor of class `Services\Cache`

# now get cache which already has need for Redis
$cache = DependencyInjection::getInstance()->initDeepStoredClass(Services\Cache::class);

# ... and now you have fully available class for caching
```

The cache class in example then looks something like following code:

```php
namespace Services;

use DateInterval;
use kalanis\kw_autoload\DependencyInjection;
use Psr\SimpleCache\CacheInterface;

final class Cache
{
    /**
     * Now this class shall expect storage like defined in PSR-16
     */

    private ?CacheInterface $cache = null;

    /**
     * @param DependencyInjection<CacheInterface> $di
     * @param class-string<CacheInterface> $cacheSystem
     */
    public function __construct(
        private readonly DependencyInjection $di,
        private readonly string              $cacheSystem,
    ) {}

    public function get(string $key, mixed $default = null): mixed
    {
        return $this->getCache()->get($key, $default);
    }

    public function set(string $key, string $value, DateInterval|int|null $ttl = null): bool
    {
        return $this->getCache()->set($key, $value, $ttl);
    }

    public function delete(string $key): bool
    {
        return $this->getCache()->delete($key);
    }

    private function getCache(): CacheInterface
    {
        if (!$cache = $this->cache) {
            $cache = $this->di->initDeepStoredClass($this->cacheSystem);
            if (!$cache instanceof CacheInterface) {
                throw new \LogicException('The preset class for caching is not an instance of CacheInterface');
            }
            $this->cache = $cache;
        }
        return $cache;
    }
}
```

And you then simply want class via DI as in modern frameworks...

```php

final readonly class Foo
{
    public function __construct(
        private Services\Cache $cache,
    ) {}

    public function do(): void
    {
        $key = 'bar';
        $data = 'baz';
        $this->cache->set($key, $data);
        $result = $this->cache->get($key);
        $this->cache->delete($key);
        if ($result != $data) {
            throw new Exception('The cache does not work!');
        }
    }
}
```

### PSR compatibility

There is adapter which allows you to be directly compatible with PSR-11. It is stored in
`\kalanis\kw_autoload\DiPsr`. So if you want to use DI psr-style or some classes wants
it just pass this class. And you're done here.

```php
kalanis\kw_autoload\DependencyInjection::getInstance()->addClassRep(new kalanis\kw_autoload\DiPsr());
```

Beware that the PSR interface itself is not a part of this package and you need to set
it yourself!

Tests
-----

It contains tests in directory ```/tests``` - just make ```/tests/Testing.php```
executable and run them. No PHPUnit, just php interpreter - again this is too low level
for something like full unit testing.

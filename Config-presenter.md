# Tables of contents
- [Purpose](#purpose)
- [Code](#code)
- [Exemple](#exemple)
    - [Console presenter](#console-presenter)
    - [Web presenter](#web-presenter)
    - [Web console presenter](#web-console-presenter)

## Purpose
Force to use specified presenter (web er console).

## Code
```php
// Add namespace at the top 
use Performance\Config;

// Set config
Config::setPresenter('console');
```
```php
Config::setPresenter($type);
```
Item | Type | Accept | Default | Required
--- | --- | --- | --- | ---
$type | `string` | `'console'` or `'web'` | `auto` | yes
***

## Exemple
Note: pay attention on the point label name.
### Console presenter
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/php-performance-tool-command-line.png" alt="PHP performance tool - Config:: setPresenter('console')" /></p>

### Web presenter
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/php-performance-tool-web-support.png" alt="PHP performance tool - Config:: setPresenter('web')" /></p>

### Web console presenter
Use the browser web console to view the test results completely.
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/php-performance-tool-full-data-review.png" alt="PHP performance tool - web console" /></p>

<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/php-performance-tool-full-web-console.png" alt="PHP performance tool - web console safari" /></p>


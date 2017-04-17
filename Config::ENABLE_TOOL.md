# Tables of contents
- [Purpose](#purpose)
- [Code](#code)
- [Exemple](#exemple)
    - [Normal state](#normal-state)
    - [With config item](#with-config-item)

## Purpose
You can enable or disable the performance tool. There are two ways. Manual by with a boolean as variable or with the help of de Laravel ENV variable.

## Code
```php
// Add namespace at the top 
use Performance\Config;

// Disable tool manual
Config::set(Config::ENABLE_TOOL, false);

// OR with the Laravel ENV file
// Disable tool by the ENV by using the APP_DEBUG value.
Config::set(Config::ENABLE_TOOL, 'ENV:APP_DEBUG');
```

***

## Exemple
Note: pay attention on the printed results.
### Normal state
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-enable-tool-true.png" alt="PHP performance tool - Config:: ENABLE_TOOL on true" /></p>

### With config item
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-enable-tool-false.png" alt="PHP performance tool - Config:: ENABLE_TOOL on false" /></p>
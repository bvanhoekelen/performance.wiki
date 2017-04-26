# Tables of contents
- [Purpose](#purpose)
- [Code](#code)
- [Exemple](#exemple)
    - [Normal state](#normal-state)
    - [With config item](#with-config-item)

## Purpose
You can specify if the console results are display live or not. When it live, the results are displayed instantly. Otherwise, the script executed first and then show the results.

## Code
```php
// Add namespace at the top 
use Performance\Config;

// Set config item console live
Config::setConsoleLive(true);  // status: true or false
```
```php
Config::setConsoleLive($status);
```
Item | Type | Accept | Default | Required
--- | --- | --- | --- | ---
$status | `bool` | `true` or `false `| `false` | yes

***

## Exemple
Note: pay attention on the red text live.
### Normal state
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-console-not-live.png" alt="PHP performance tool - Config:: CONSOLE_LIVE not live" /></p>

### With config item
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-console-live.png" alt="PHP performance tool - Config:: CONSOLE_LIVE with mask" /></p>
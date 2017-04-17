# Tables of contents
- [How to set or get a config item](#how-to-set-or-get-a-config-item)
- [List of config items](#list-of-config-items)

***

## How to set or get a config item
```php
// Add namespace at the top
use Performance\Config;

// Set config item
Config::set(Config::CONSOLE_LIVE, true);

// Get config item 
Config::get(Config::CONSOLE_LIVE);
```

## List of config items
Config item | type | default | explanation
--- | --- | --- | ---
[Config::CONSOLE_LIVE](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3ACONSOLE_LIVE) | boolean | `false` | Determined if the console results are live or not
[Config::POINT_LABEL_LTRIM](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3APOINT_LABEL_LTRIM) | string | `false` | You can specify the left characters you want to strip form the point label
[Config::POINT_LABEL_RTRIM](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3APOINT_LABEL_RTRIM) | string | `false` | You can specify the right characters you want to strip form the point label
[Config::ENABLE_TOOL](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3AENABLE_TOOL) | string or boolean | `true` | You can enable or disable the performance tool by boolean or ENV variable 
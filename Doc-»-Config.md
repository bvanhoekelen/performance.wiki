# Tables of contents
- [How to set or get a config item](#how-to-set-or-get-a-config-item)
- [List of config items](#list-of-config-items)

***

## How to set or get a config item
```php
// Add namespace at the top
use Performance\Config;

// Set config item
Config::setConsoleLive(true);
```

## List of config items
Config item | type | default | explanation
--- | --- | --- | ---
[Config::setConsoleLive()](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3ACONSOLE_LIVE) | boolean | `false` | Determined if the console results are live or not
[Config::setPointLabelLTrim()](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3APOINT_LABEL_LTRIM) | string | `false` | You can specify the left characters you want to strip form the point label
[Config::setPointLabelRTrim()](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3APOINT_LABEL_RTRIM) | string | `false` | You can specify the right characters you want to strip form the point label
[Config::setEnableTool()](https://github.com/bvanhoekelen/performance/wiki/Config%3A%3AENABLE_TOOL) | string or boolean | `true` | You can enable or disable the performance tool by boolean or ENV variable 
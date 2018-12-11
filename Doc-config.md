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
Config item | default | explanation
--- | --- | ---
[Config::setConsoleLive()](https://github.com/bvanhoekelen/performance/wiki/Config-console-live) | `false` | Determined if the console results are live or not
[Config::setPointLabelLTrim()](https://github.com/bvanhoekelen/performance/wiki/Config-point-label-L-trim) | `false` | You can specify the left characters you want to strip form the point label
[Config::setPointLabelRTrim()](https://github.com/bvanhoekelen/performance/wiki/Config-point-label-R-trim) | `false` | You can specify the right characters you want to strip form the point label
[Config::setEnableTool()](https://github.com/bvanhoekelen/performance/wiki/Config-enable-tool) | `true` | You can enable or disable the performance tool by boolean or ENV variable 
[Config::setQueryLog()](https://github.com/bvanhoekelen/performance/wiki/Config-query-log) | `false` | Track database events using the laravel query log
[Config::setPresenter()](https://github.com/bvanhoekelen/performance/wiki/Config-presenter) | `auto` | Force to use specified presenter (web er console)
[Config::setPointLabelNice()](https://github.com/bvanhoekelen/performance/wiki/Config-point-label-nice) | `false` | Formate the point label from 'CamelCase' to 'Camel Case'
[Config::setRunInformation()](https://github.com/bvanhoekelen/performance/wiki/Config-run-information) | `false` | Display current username and php process id
Config::setClearScreen() | `true` | Clean terminal screen before test

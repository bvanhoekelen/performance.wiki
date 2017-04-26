# Tables of contents
- [Purpose](#purpose)
- [Code](#code)
- [Exemple](#exemple)
    - [Normal state](#normal-state)
    - [With config item](#with-config-item)
    - [Code fragment](#code-fragment)

## Purpose
You can specify the left characters you want to strip from the point label.

Related config item [Config::setPointLabelRTrim()](https://github.com/bvanhoekelen/performance/wiki/Config-point-label-R-trim)

## Code
```php
// Add namespace at the top 
use Performance\Config;

// Set config
Config::setPointLabelLTrim('stringAsMasker');
```
```php
Config:: setPointLabelLTrim($mask);
```
Item | Type | Accept | Default | Required
--- | --- | --- | --- | ---
$mask | `string` | `'mask'`| `false` | yes
***

***

## Exemple
Note: pay attention on the point label name.
### Normal state
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-without-mask.png" alt="PHP performance tool - Config::POINT_LABEL_LTRIM without mask" /></p>

### With config item
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-with-mask.png" alt="PHP performance tool - Config::POINT_LABEL_LTRIM with mask" /></p>

## Code fragment
```php
use Performance\Performance;
use Performance\Config;

// Bootstrap class
$foo = new Foo();

class Foo
{
    public function __construct()
    {
        // You can specify the characters you want to strip
        Config::setPointLabelLTrim('synchronize');
        Config::setPointLabelRTrim('Run');

        $this->synchronizeTaskARun();
        $this->synchronizeTaskBRun();
        $this->synchronizeTaskCRun();

        // Finish all tasks and show test results
        Performance::results();
    }

    public function synchronizeTaskARun()
    {
        // Set point Task A
        Performance::point(__FUNCTION__);

        //
        // Run code
        sleep(1);
        //

        // Finish point Task A
        Performance::finish();
    }

    public function synchronizeTaskBRun()
    {
        // Set point Task B
        Performance::point(__FUNCTION__);

        //
        // Run code
        sleep(1);
        //

        // Finish point Task B
        Performance::finish();
    }

    public function synchronizeTaskCRun()
    {
        // Set point Task C
        Performance::point(__FUNCTION__);

        //
        // Run code
        sleep(1);
        //

        // Finish point Task C
        Performance::finish();
    }
}
```
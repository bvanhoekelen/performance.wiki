# Tables of contents
- [Purpose](#purpose)
- [Code](#code)
- [Exemple](#exemple)
    - [Normal](#normal)
    - [Nice label](#nice-label)
    - [Code fragment](#code-fragment)

## Purpose
You can track query and query time by using the Laravel query log inside the performance tool.

## Code
```php
// Add namespace at the top 
use Performance\Config;

// Set config
Config::setPointLabelNice(true);
```
```php
Config::setPointLabelNice($status);
```
Item | Type | Accept | Default | Optional
--- | --- | --- | --- | ---
$status | `bool` | `true` or `false `| `false` | no
***

## Exemple
Note: pay attention on the point label name.
### Query log resume
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-point-label-nice-false.png" alt="PHP performance tool - Config::setPointLabelNice(true)" /></p>

### Query log full
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/config-point-label-nice-true.png" alt="PHP performance tool - Config::setPointLabelNice(true, 'full')" /></p>

## Code fragment
```php
use Performance\Performance;
use Performance\Config;

class Foo
{
    public function __construct()
    {
        // The point label nice wil converter 'CamelCase' to 'Camel case'
        Config::setPointLabelNice(true);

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
        usleep(2000);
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
        usleep(2000);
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
        usleep(2000);
        //

        // Finish point Task C
        Performance::finish();
    }
}
```
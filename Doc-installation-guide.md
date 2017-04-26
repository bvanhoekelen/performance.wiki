# Tables of contents
- [Installation for laravel](#install-with-Laravel)
- [Installation for composer](#install-with-composer)

***

## Install with Laravel
Get PHP performance tool by running the composer command in the command line. 
```{r, engine='bash', count_lines}
 $ composer require bvanhoekelen/performance
```

Open your file for the performance test.
```php
// Add namespace at the top
use Performance\Performance;

// Set measure point
Performance::point();

//
// Run test code
//

// Finish all tasks and show test results
Performance::results();
```

## Install with composer
Get PHP performance by running the composer command in the command line. 
```{r, engine='bash', count_lines}
 $ composer require bvanhoekelen/performance
```

Open your file for the performance test.
```php
// Require vender autoload
require_once('../vendor/autoload.php');

// Add namespace at the top
use Performance\Performance;

// Set measure point
Performance::point();

//
// Run test code
//

// Finish all tasks and show test results
Performance::results();

# Welcome to the php performance tool wiki!

<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/php-performance-tool.png" alt="PHP performance tool" /></p>

## Documentation
- [Installation guide](/bvanhoekelen/performance/wiki/Doc-%C2%BB-Installation-guide)
- [How to use](/bvanhoekelen/performance/wiki/Doc-%C2%BB-How-to-use)
- [Function overview](/bvanhoekelen/performance/wiki/Doc-%C2%BB-functions)
- [Config overview](/bvanhoekelen/performance/wiki/Doc-%C2%BB-config)

***

## Easy to use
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
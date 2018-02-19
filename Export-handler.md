# Tables of contents
- [Purpose](#purpose)
- [Code](#code)
- [Exemple](#exemple)
    - [Export to array object](#export-to-array-object)
    - [Export to Json](#export-to-json)
    - [Export to file](#export-to-file)
    - [Code fragment](#code-fragment)

## Purpose
Export points and config to array, json or file.

## Code
```php
// Finish all tasks and show test results
$export = Performance::results(); // Print and return export handler
// OR USE
$export = Performance::export(); // Only return export handler

// Return all information
print_r($export->get());
```
***

## Exemple
Note: pay attention on the point label name.
### Export to array object
```php
$export = Performance::export(); // Only return export

// Return all information
print_r($export->get());
```
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/export-array.png" alt="PHP performance tool export to array object" /></p>

### Export to Json
```php
$export = Performance::export(); // Only return export

// Return all information
print_r($export->toJson());
```
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/export-json.png" alt="PHP performance tool export to Json" /></p>

### Export to file
```php
$export = Performance::export(); // Only return export

// Return all information
print_r($export->toFile('export.txt'));
```
<p align="center"><img src="/bvanhoekelen/performance/raw/master/assets/raw/export-file.png" alt="PHP performance tool export to file" /></p>

## Code fragment
```php
use Performance\Performance;

/*
 * One simply performance check
 */

Performance::point();
// Run task A
for($x = 0; $x < 100; $x++)
{
    echo ".";
}

Performance::message('This is a message');

// Finish all tasks and show test results
$export = Performance::results(); // Print and return export handler
// OR USE
$export = Performance::export(); // Only return export handler

// Return all information
print_r($export->get());

// Return all information in Json
print_r($export->toJson());

// Return only config
print_r($export->config()->get());

// Return only points in Json
print_r($export->points()->toJson());

// Export to file
print_r($export->toFile('export.txt'));
```
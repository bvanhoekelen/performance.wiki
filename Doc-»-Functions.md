# Tables of contents
- [Performance::point()](#point)
- [Performance::message()](#message)
- [Performance::finish()](#finish)
- [Performance::export()](#export)
- [Performance::results()](#results)

***

## Point
Set measuring point with or without a label

```php
Performance::point( <optional:$label> );
```

## Message
Set a message associated with the point

```php
Performance::message( <$message>, <optional:$newLine>);
```

## Finish
Finish previous measuring point 

```php
Performance::finish();
```

## Export
Return the export helper only

```php
Performance::export();
```

## Results
Finish all measuring points and return the export helper

```php
Performance::results();
```
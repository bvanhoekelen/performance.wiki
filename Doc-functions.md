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
Performance::point( <optional:$label>, <optional:$isMultiplePoint> );
```
Item | Type | Optional | Default | Explanation
--- | --- | --- | --- | ---
$label | String | No |  | Enter point label
$isMultiplePoint | Boolean | Yes | `False` | Is multiple point (TRUE) or is not (FALSE)

## Message
Set a message associated with the point

```php
Performance::message( <$message>, <optional:$newLine>);
```
Item | Type | Optional | Default | Explanation
--- | --- | --- | --- | ---
$message | String | No |  | Enter message
$newLine | Boolean | Yes | `True` | Massage on new line (TRUE) or on same line (FALSE)

## Finish
Finish previous measuring point 

```php
Performance::finish( <optional:$multiplePointLabel> );
```
Item | Type | Optional | Default | Explanation
--- | --- | --- | --- | ---
$multiplePointLabel | String | Yes | `Null` | Enter multiple point label to finish or finish current normal point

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
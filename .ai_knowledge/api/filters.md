# ODS AngularJS Filters Reference

## ODS Platform Helpers

### imageify
Converts a text URL into an HTML `<img>` tag.
**Usage:** `{{ url | imageify }}`

### videoify
Converts a text URL (YouTube/Vimeo) into an embedded video player.
**Usage:** `{{ url | videoify }}`

### imageUrl
Returns a viewable URL for an ODS `file` field.
**Usage:** `{{ fileField | imageUrl:context }}`
**Params:** `context` (DatasetContext)

### thumbnailUrl
Returns a thumbnail URL for an ODS `file` field.
**Usage:** `{{ fileField | thumbnailUrl:context }}`
**Params:** `context` (DatasetContext)

### themeColor
Returns the hex color code for a dataset theme.
**Usage:** `{{ themeName | themeColor }}`

### themeSlug
Returns the URL-friendly slug of a theme name.
**Usage:** `{{ themeName | themeSlug }}`

### fieldsFilter
Filters a list of field objects by name.
**Usage:** `{{ fields | fieldsFilter:fieldNames }}`
**Params:** `fieldNames` (Array of strings)

### shortSummary
Extracts a short HTML summary from text.
**Usage:** `{{ htmlContent | shortSummary:length }}`

### shortTextSummary
Extracts a short plain-text summary (strips HTML).
**Usage:** `{{ textContent | shortTextSummary:length }}`

### nofollow
Adds `rel="nofollow"` and `target="_blank"` to links in HTML.
**Usage:** `{{ htmlContent | nofollow }}`

## Date & Time (Moment.js)

### moment
Formats a date.
**Usage:** `{{ date | moment:formatString }}`
**Example:** `{{ date | moment:'DD/MM/YYYY' }}`

### timesince
Displays relative time (e.g., "2 hours ago").
**Usage:** `{{ date | timesince }}`

### momentadd
Adds time to a date.
**Usage:** `{{ date | momentadd:unit:amount }}`
**Params:** `unit` ('days', 'months'), `amount` (number)

### momentdiff
Calculates difference between two dates.
**Usage:** `{{ endDate | momentdiff:startDate:unit }}`

### isAfter / isBefore
Boolean date comparison.
**Usage:** `{{ date1 | isAfter:date2 }}`

## Text Manipulation

### capitalize
Capitalizes first letter.
**Usage:** `{{ text | capitalize }}`

### truncate
Truncates text with ellipsis.
**Usage:** `{{ text | truncate:length }}`

### slugify
Converts to slug (lowercase, dashes).
**Usage:** `{{ text | slugify }}`

### normalize
Removes accents/special chars.
**Usage:** `{{ text | normalize }}`

### split
Splits string into array.
**Usage:** `{{ string | split:separator }}`

### uriEncode
URI encoding (ignores protocol).
**Usage:** `{{ text | uriEncode }}`

### uriComponentEncode
Full URI component encoding.
**Usage:** `{{ text | uriComponentEncode }}`

## Logic & Math

### math
Performs math operations.
**Usage:** `{{ value | math:function:operand }}`
**Functions:** `abs`, `ceil`, `floor`, `round`, `sqrt`, `pow`, `+`, `-`, `/`, `*`

### isDefined
Returns true if defined.
**Usage:** `{{ val | isDefined }}`

### isEmpty
Returns true if empty (string/array/object).
**Usage:** `{{ val | isEmpty }}`

## JSON & Objects

### keys / values
Returns keys or values array.
**Usage:** `{{ obj | keys }}`, `{{ obj | values }}`

### numKeys
Returns key count.
**Usage:** `{{ obj | numKeys }}`

### toObject
Converts array of objects to object keyed by property.
**Usage:** `{{ array | toObject:keyProperty }}`

### join
Joins array to string.
**Usage:** `{{ array | join:separator }}`

### fromjson
Parses JSON string to object.
**Usage:** `{{ jsonString | fromjson }}`

### stringify
Converts object to JSON string.
**Usage:** `{{ obj | stringify }}`

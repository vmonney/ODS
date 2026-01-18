# ODS AngularJS Filters Reference

This reference lists all available AngularJS filters in the OpenDataSoft environment.
**Usage Rule:** Use these filters within `{{ }}` expressions or `ng-bind` directives. Do not try to import external JS libraries for these tasks.

## 1. ODS Specific (Platform Helpers)
> **Use Case:** Handling dataset metadata, images, and ODS-specific data types.

- **`imageify`**: Converts a text URL into an HTML `<img>` tag.
- usage
{{ imageify_expression | imageify }}

- parameters
Param	Type	Details
url	
string
A url pointing to an image file (with a jpg, jpeg, png or gif extension)
- returns
string
An img tag pointing to the image.

- **`videoify`**: Converts a text URL (YouTube/Vimeo) into an embedded video player.
- usage
{{ videoify_expression | videoify }}
- parameters
Param	Type	Details
url	
string
A youtube, dailymotion or vimeo URL.

- returns
string
An iframe tag including the relevant video player configured with the input url



- **`imageUrl`**: Processes an ODS image field object to return a viewable URL.
- usage
{{ imageUrl_expression | imageUrl:context }}
- parameters
Param	Type	Details
fieldValue	
Object
A record field of type file

context	
DatasetContext
CatalogContext
The context from which the record is extracted
- returns
string
A url pointing to the file itself.



- **`thumbnailUrl`**: Similar to `imageUrl` but returns the thumbnail version (faster loading).
- usage
{{ thumbnailUrl_expression | thumbnailUrl:context }}
- parameters
Param	Type	Details
fieldValue	
Object
A record field of type file

context	
DatasetContext
CatalogContext
The context from which the record is extracted
- returns
string
A url pointing to a thumbnail of the file.


- **`themeColor`**: Returns the hexadecimal color code associated with a dataset theme name.
- usage
{{ themeColor_expression | themeColor }}
- parameters
Param	Type	Details
theme	
string
A theme's slug (that is, its name normalized, see themeSlug)
- returns
string
The hexadecimal color code for this theme, as defined through ODSWidgetsConfig's theme setting.
- **`themeSlug`**: Converts a theme name into its URL-friendly slug.
- usage
{{ themeSlug_expression | themeSlug }}
- parameters
Param	Type	Details
themeName	
string
A theme's full name
- returns

string
The slugified (that is normalized, with dashes instead of spaces) version of themeName.
- **`fieldsFilter`**: Filters a list of fields based on specific criteria (often used in `ods-dataset-context`).
- usage
{{ fieldsFilter_expression | fieldsFilter:fields }}
- parameters
Param	Type	Details
fieldNames	
string[]
A list of field names.

fields	
Object[]
A list of fields as returned by the API.
- returns

Object[]
A sublist of the fields input, containing only fields which are referenced in the fieldNames attribute.
- **`shortSummary`**: Extracts a short summary from dataset metadata (HTML aware).
- usage
{{ shortSummary_expression | shortSummary:length }}
- parameters
Param	Type	Details
text	
string
Some HTML

length	
number
The maximum length of the summary
- returns
string
A short summary from the given text, usually the first paragraph. If longer than the required length, an ellipsis will be made. This function should not be used with unsafe HTML.

- **`shortTextSummary`**: Extracts a short summary as plain text (strips HTML).
- usage
{{ shortTextSummary_expression | shortTextSummary:length }}
- parameters
Param	Type	Details
text	
string
Some text

length	
number
The maximum length of the summary
- returns
string
A short summary from the given text, usually the first paragraph. If longer than the required length, an ellipsis will be made.

- **`nofollow`**: Adds `rel="nofollow"` attributes to links within an HTML string (SEO safety).
- usage
{{ nofollow_expression | nofollow }}
- parameters
Param	Type	Details
html	
string
A string of html code.
- returns
string
The input html code with all link tags now including the attributes target="_blank" and rel="nofollow"

## 2. Date & Time (Moment.js Wrappers)
> **Use Case:** Formatting dates directly in the view.
> **Note:** ODS uses Moment.js syntax.

- **`moment`**: Formats a date string.
-usage 
{{ moment_expression | moment:format }}
- parameters
Param	Type	Details
date	
string
Date
Number
Array
Moment
A date

format	
string
See http://momentjs.com/docs/#/displaying/format/ for the full list of options
- returns 
string
The input date, formatted.

  - *Syntax:* `date_variable | moment : 'format_string'`
  - *Example:* `{{ record.fields.date | moment : 'DD/MM/YYYY' }}`
- **`timesince`**: Displays time elapsed since the date (e.g., "2 hours ago").
- usage
{{ timesince_expression | timesince }}
-parameters
Param	Type	Details
date	
string
Date
Number
Array
Moment
A date
- returns
Returns
string
A fully localized string describing the time between the input date and now. For example: "A few seconds ago"
- **`momentadd`**: Adds time to a date.
  - usage
  {{ momentadd_expression | momentadd:precision:number }}
  - parameters
  Param	Type	Details
date	
string
Date
Number
Array
Moment
A date

precision	
string
A unit describing the type of the number parameter. Can be any of years, quarters, months, weeks, days, hours, minutes, seconds or milliseconds.

number	
number
How many years, hours, minutes (depending on precision) should be added. Can be a negative number.
- returns

Moment
A date
    - *Example:* `{{ '2023-01-01' | momentadd : 'days' : 7 }}`

- **`momentdiff`**: Calculates the difference between two dates.
- usage
{{ momentdiff_expression | momentdiff:date2:measurement }}

  - *Example:* `{{ end_date | momentdiff : start_date : 'days' }}`
- **`isAfter`**: Boolean check if date A is after date B.
- **`isBefore`**: Boolean check if date A is before date B.

## 3. Text Manipulation & Formatting
> **Use Case:** Cleaning or formatting strings for display.

- **`capitalize`**: Capitalizes the first letter of the string.
- **`truncate`**: Cuts text after a specific number of characters and adds "...".
  - *Example:* `{{ description | truncate : 100 }}`
- **`slugify`**: Converts text to a URL-friendly slug (lowercase, dashes).
- **`normalize`**: Removes accents and special characters (e.g., "Crème" -> "Creme").
- **`split`**: Splits a string into an array based on a separator.
  - *Example:* `ng-repeat="tag in record.fields.tags | split : ','"`
- **`uriEncode`**: Standard URI encoding.
- **`uriComponentEncode`**: Standard URI Component encoding (for query parameters).

## 4. Logic & Math
> **Use Case:** Performing simple checks or calculations in the template.

- **`math`**: Performs a mathematical calculation.
  - *Syntax:* `value | math : 'expression' : operand`
  - *Example:* `{{ 100 | math : '/' : 2 }}` (Result: 50)
- **`isDefined`**: Returns true if the value is not undefined.
- **`isEmpty`**: Returns true if the string, array, or object is empty.
  - *Usage:* `ng-if="myList | isEmpty"`

## 5. Object & Array Manipulation (JSON)
> **Use Case:** Handling complex data structures returned by APIs.

- **`keys`**: Returns an array of keys from an object.
- **`values`**: Returns an array of values from an object.
- **`numKeys`**: Returns the count of keys in an object.
- **`toObject`**: Converts an array into an object.
- **`join`**: Joins an array into a string.
  - *Example:* `{{ ['A', 'B'] | join : ' - ' }}` (Result: "A - B")
- **`fromjson`**: Parses a JSON string into an object/array.
  - *Crucial for:* ODS fields that contain stringified JSON.
- **`stringify`**: Converts an object to a JSON string (useful for debugging).
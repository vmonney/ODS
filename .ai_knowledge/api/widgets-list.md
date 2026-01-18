# ODS Widgets - Functional Classification
This list classifies all available widgets by usage intent to facilitate selection by AI.
## 1. Contexts (Data Loading)

> **Role:** Load data and expose the `ctx` (or `context`) object. No data widget works without them.
### ods-dataset-context
The fundamental widget. Loads a dataset.

#### Usage
```html
<ods-dataset-context
       context="{string}"
       dataset="{string}"
       domain="{string}"
       apikey="{string}"
       sort="{string}"
       parameters="{object}"
       refresh-delay="{number}"
       parameters-from-context="{string}"
       url-sync="{boolean}">
</ods-dataset-context>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *string* | (mandatory) Name, or list of names separated by commas, of context(s) to declare. Context names must be in lowercase, can only contain alphanumerical characters, and cannot begin with a number, "data", or "x". |
| `dataset` | *string* | (mandatory) Identifier of the dataset(s) on which the context is based. |
| `domain` | *string* | Domain where the dataset(s) can be found. Since the domain value is used to construct a URL to an API root, it can be:<br>an alphanumeric string (e.g., mydomain): it will assume that it is a Huwise domain (e.g., mydomain.huwise.com)<br>a hostname (e.g., data.mydomain.com)<br>a relative path (e.g., /monitoring): it will be relative to the hostname of the current page<br>a hostname and a path (e.g., data.mydomain.com/monitoring)<br>By default, if the domain parameter is not set, ODSWidgetsConfig.defaultDomain is used.<br>(default: ODSWidgetsConfig.defaultDomain) |
| `apikey` | *string* | API key to use in every API call for the context (see Generating an API key).<br>(default: none) |
| `sort` | *string* | Sorts expression to apply by default to all widgets plugged to the declared context. The expression should be written using one of the following syntaxes:<br>field for an ascending order,<br>-field for a descending order.<br>(default: none) |
| `parameters` | *object* | Object holding parameters to apply to the context when it is created. Any parameter from the API can be used here (such as q or refine.FIELD).<br>(default: none) |
| `refreshDelay` | *number* | Number of milliseconds to wait before the context is automatically refreshed. If this parameter is not set, the context will not automatically refresh. The minimum delay is 10000ms.<br>(default: none) |
| `parametersFromContext` | *string* | Name of another declared context to replicate the parameters and queries from. Any modification on the parameters of this context or the original one will be applied to both.<br>(default: none) |
| `urlSync` | *boolean* | Enables the synchronization of the parameters to the page's parameters (query string). When sharing the page with parameters in the URL, the context will use them; and if the context parameters change, the URL parameters will change.<br>Note: if this parameter is enabled, parameters and parametersFromContext won't have any effect. There can only be a single context with URL synchronization enabled. Else the behavior will be unpredictable.<br>(default: none) |

#### Examples
```html
<ods-dataset-context context="trees,events"
                     trees-dataset="les-arbres-remarquables-de-paris"
                     trees-domain="https://documentation-resources.huwise.com/"
                     events-dataset="evenements-publics-openagenda-extract"
                     events-domain="https://documentation-resources.huwise.com/">
     <!-- Shows a list of the trees -->
     <ods-table context="trees"></ods-table>
     <!-- Shows a map of events -->
     <ods-map context="events"></ods-map>
</ods-dataset-context>

<ods-dataset-context context="demographics"
                     demographics-dataset="us-cities-demographics"
                     demographics-domain="https://documentation-resources.huwise.com/"
                     demographics-parameters="{'q': 'Santa', 'refine.state': 'California'}">
      <!-- Demographics for all cities in California that have 'Santa' in their name -->
      <ods-table context="demographics"></ods-table>
</ods-dataset-context>
```

### ods-catalog-context
Loads the entire catalog (to list datasets or themes).

#### Usage
```html
<ods-catalog-context
       context="{string}"
       domain="{string}"
       apikey="{string}"
       parameters="{object}"
       url-sync="{boolean}">
</ods-catalog-context>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *string* | (mandatory) Name, or list of names separated by commas, of context(s) to declare. Context names must be in lowercase, can only contain alphanumerical characters, and cannot begin with a number, "data", or "x". |
| `domain` | *string* | Domain where the dataset(s) can be found. Since the domain value is used to construct an URL to an API root, it can be:<br>an alphanumeric string (e.g., mydomain): it will assume that it is a Huwise domain (e.g., mydomain.huwise.com)<br>a hostname (e.g., data.mydomain.com)<br>a relative path (e.g., /monitoring): it will be relative to the hostname of the current page<br>a hostname and a path (e.g., data.mydomain.com/monitoring)<br>By default, if the domain parameter is not set, ODSWidgetsConfig.defaultDomain is used.<br>(default: ODSWidgetsConfig.defaultDomain) |
| `apikey` | *string* | API key to use in every API call for the context. For more information, (see Generating an API key).<br>(default: none) |
| `parameters` | *object* | Object holding parameters to apply to the context when it is created<br>(default: none) |
| `urlSync` | *boolean* | Enables synchronization of the parameters to the page's parameters (query string). When sharing the page with parameters in the URL, the context will use them; and if the context parameters change, the URL parameters will change as well. Note that if this parameter is enabled, parameters and parametersFromContext won't have any effect. There can also only be a single context with URL synchronization enabled, else the behavior will be unpredictable.<br>(default: none) |

#### Examples
```html
<ods-catalog-context context="examples"
                     examples-domain="https://documentation-resources.huwise.com/">
    <ods-most-popular-datasets context="examples"></ods-most-popular-datasets>
</ods-catalog-context>

<ods-catalog-context context="examples"
                     examples-domain="https://documentation-resources.huwise.com/">
 
    <ul>
        <ods-result-enumerator context="examples">
            <li>
                <a ng-href="{{context.domainUrl + '/explore/dataset/' + item.datasetid + '/'}}" target="_blank">{{item.datasetid}}</a>
            </li>
        </ods-result-enumerator>
    </ul>
</ods-catalog-context>
```

### ods-domain-statistics
Loads global portal metadata (number of datasets, etc.).

#### Usage
```html
<ods-domain-statistics
       context="{DatasetContext}">
</ods-domain-statistics>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Catalog Context to use |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="examples"
                         examples-domain="https://documentation-resources.huwise.com/"
                         ods-domain-statistics>
        <p>Our portal has {{examples.stats.dataset}} datasets, described by {{examples.stats.theme}} themes
        and {{examples.stats.keyword}} keywords.</p>
        <p>{{examples.stats.publisher}} publishers have contributed.</p>
    </ods-catalog-context>
  </body>
</html>
```

## 2. Visualization (Charts & Analytics)

> **Role:** Graphical representation of aggregated data.
### ods-chart
Main container for charts.

#### Usage
```html
<ods-chart
       timescale="{string}"
       label-x="{string}"
       single-y-axis="{boolean}"
       single-y-axis-label="{string}"
       min="{integer}"
       max="{integer}"
       step="{integer}"
       scientific-display="{boolean}"
       logarithmic="{boolean}"
       display-legend="{boolean}"
       align-month="{boolean}"
       labels-x-length="{integer}">
</ods-chart>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `timescale` | *string* | Works only with timeseries. If it defines the default timescale to use to display the X-axis. It does not affect how the different series are requested (they have their own timescale) but enforces X-axis intervals.<br>(default: none) |
| `labelX` | *string* | If set, it overrides the default X-axis label. The default label is generated from the series.<br>(default: none) |
| `singleYAxis` | *boolean* | Enforces the use of only one Y-axis for all series. In this case, specific Y-axis parameters defined for each series will be ignored.<br>(default: false) |
| `singleYAxisLabel` | *string* | Sets the label for the single Y-axis. |
| `min` | *integer* | Sets the min displayed value for Y-axis. Active only when singleYAxis is true.<br>(default: null) |
| `max` | *integer* | Sets the max displayed value for Y-axis. Active only when singleYAxis is true.<br>(default: null) |
| `step` | *integer* | Specifies the step between each tick on the Y axis. If not defined, it is computed automatically. Active only when singleYAxis is true.<br>(default: null) |
| `scientificDisplay` | *boolean* | When set to false, force the full display of the numbers on the Y-axis. Active only when singleYAxis is true.<br>(default: true) |
| `logarithmic` | *boolean* | Uses a logarithmic scale for Y-axis. Active only when singleYAxis is true.<br>(default: false) |
| `displayLegend` | *boolean* | Enables or disables the display of series legend. Active only when singleYAxis is true.<br>(default: true) |
| `alignMonth` | *boolean* | Aligns the month values with the month label. The old behavior aligns values with the middle of the month. Setting this parameter to false reverts to the old behavior.<br>(default: true) |
| `labelsXLength` | *integer* | Sets the maximum number of characters displayed for the X-axis labels.<br>(default: 12) |

#### Examples
```html
<ods-dataset-context context="trees"
                     trees-dataset="les-arbres-remarquables-de-paris"
                     trees-domain="documentation-resources">
    <ods-chart>
        <ods-chart-query context="trees" field-x="espece" maxpoints="10">
            <ods-chart-serie expression-y="circonference_en_cm" chart-type="column" function-y="MAX" color="#66c2a5">
            </ods-chart-serie>
        </ods-chart-query>
    </ods-chart>
</ods-dataset-context>
You can display multiple series from the same dataset on the same chart:
<ods-dataset-context context="trees"
                     trees-dataset="les-arbres-remarquables-de-paris"
                     trees-domain="documentation-resources">
    <ods-chart>
        <ods-chart-query context="trees" field-x="espece" maxpoints="10">
            <ods-chart-serie expression-y="circonference_en_cm" chart-type="column" function-y="AVG" color="#66c2a5">
            </ods-chart-serie>
            <ods-chart-serie expression-y="hauteur_en_m" chart-type="column" function-y="AVG" color="#fc8d62">
            </ods-chart-serie>
        </ods-chart-query>
    </ods-chart>
</ods-dataset-context>
You can display multiple series from multiple datasets on the same chart:
<ods-dataset-context context="commute,demographics"
                     commute-dataset="commute-time-us-counties"
                     commute-domain="https://documentation-resources.huwise.com/"
                     demographics-dataset="us-cities-demographics"
                     demographics-domain="https://documentation-resources.huwise.com/">
    <ods-chart align-month="true">
        <ods-chart-query context="commute" field-x="state" maxpoints="20">
            <ods-chart-serie expression-y="mean_commuting_time" chart-type="column" function-y="AVG" color="#66c2a5" scientific-display="true">
            </ods-chart-serie>
        </ods-chart-query>
        <ods-chart-query context="demographics" field-x="state" maxpoints="20">
            <ods-chart-serie expression-y="count" chart-type="column" function-y="SUM" color="#fc8d62" scientific-display="true">
            </ods-chart-serie>
        </ods-chart-query>
    </ods-chart>
</ods-dataset-context>
```

### ods-chart-query
Defines the data query for the chart.

#### Usage
```html
<ods-chart-query
       field-x="{string}"
       timescale="{string}"
       maxpoints="{integer}"
       stacked="{string}"
       reverse-stacks="{boolean}"
       series-breakdown="{string}"
       series-breakdown-timescale="{string}"
       category-colors="{object}"
       sort="{string}">
</ods-chart-query>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `fieldX` | *string* | Sets the field that is used to compute the aggregations during the analysis query. |
| `timescale` | *string* | Works only with timeseries (when fieldX is a date or datetime). Y values will be computed against this interval. For example, if you have daily values in a dataset and ask for a "month" timescale, the Y values for the series inside this query will aggregated month by month and computed.<br>(default: "year") |
| `maxpoints` | *integer* | Defines the maximum number of points fetched by the query. With a value of 0, all points will be fetched by the query.<br>(default: 50) |
| `stacked` | *string* | Stacks the resulting charts. Stacked values can 'normal' or 'percent'. Only works with columns, bar, line, spline, area, and spline area charts.<br>(default: null) |
| `reverseStacks` | *boolean* | Reverses the order of the displayed stack. Only works with stacked charts when the singleYAxis option is not active on the chart.<br>(default: false) |
| `seriesBreakdown` | *string* | When declared, all series are broken down by the defined facet.<br>(default: none) |
| `seriesBreakdownTimescale` | *string* | If the breakdown facet is a time serie (date or datetime), it defines the aggregation level for this facet.<br>(default: true) |
| `categoryColors` | *object* | A object containing a color for each category name. For example: {'my value': '#FF0000', 'my other value': '#0000FF'}<br>(default: {}) |
| `sort` | *string* | Displays the results in a specific order. The following values are available:<br>To sort based on horizontal axis, use x or -x. For date-based axes, you need to include the name of the field, and the highest precision in the displayed data. For example, if the field name is mydate, and the data includes the year, you can use x.mydate.year.<br>To sort based on the displayed values, use y or -y if there is a single serie. If there are multiple series, use series{n}-{m} where n is the {n}th ods-chart-query, and m is the {m}th ods-chart-serie<br>(default: none) |

#### Examples
```html

```

### ods-chart-serie
Defines the visualization type (bar, line, pie...).

#### Usage
```html
<ods-chart-serie
       [chart-type]="{string}"
       [function-y]="{string}"
       [expression-y]="{string}"
       [color]="{string}"
       [label-y]="{string}"
       labelsposition="{string}"
       innersize="{number}"
       [cumulative]="{boolean}"
       logarithmic="{boolean}"
       min="{integer}"
       max="{integer}"
       step="{integer}"
       index="{integer}"
       scientific-display="{boolean}"
       [display-units]="{boolean}"
       [display-values]="{boolean}"
       [display-stack-values]="{boolean}"
       [multiplier]="{number}"
       [color-thresholds]="{string}"
       [subsets]="{string}"
       [subseries]="{boolean}"
       [refine-on-click-context]="{string}"
       [refine-on-click[context]-context-field]="{string}">
</ods-chart-serie>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `[chartType]` | *string* | Available types are: 'line', 'spline', 'arearange', 'areasplinerange', 'columnrange', 'area', 'areaspline', 'column', 'bar', 'pie', 'scatter' |
| `[functionY]` | *string* | Sets up the function that will be used to calculate aggregation value. 'COUNT' counts the number of documents for each category defined by expressionY. |
| `[expressionY]` | *string* | Sets up the facet used for aggregation |
| `[color]` | *string* | Defines the color used for this serie. see colors below |
| `[labelY]` | *string* | Specifies a custom label for the series |
| `labelsposition` | *string* | Specifies the position of labels. The authorized values are 'inside' or 'outside' (for pie charts only).<br>(default: 'outside') |
| `innersize` | *number* | This parameter can be used to change a pie chart into a donut by creating a hole in the center. The value is expressed in pixels.<br>(default: 0) |
| `[cumulative]` | *boolean* | Y values are accumulated |
| `logarithmic` | *boolean* | Displays the serie using a logarithmic scale<br>(default: false) |
| `min` | *integer* | Minimum value to be displayed on the Y-axis. If not defined, it is computed automatically.<br>(default: null) |
| `max` | *integer* | Maximum value to be displayed on the Y axis. If not defined, it is computed automatically.<br>(default: null) |
| `step` | *integer* | Specifies the step between each tick on the Y-axis. If not defined, it is computed automatically.<br>(default: null) |
| `index` | *integer* | Forces the display order of the serie. The higher is on top, the lower is below (starts from 1).<br>(default: null) |
| `scientificDisplay` | *boolean* | When set to false, force the full display of the numbers on the Y-axis.<br>(default: true) |
| `[displayUnits]` | *boolean* | Enables the display of the units defined for the field in the tooltip |
| `[displayValues]` | *boolean* | Enables the display of each invidual values in stacks |
| `[displayStackValues]` | *boolean* | Enables the display of the cumulated values on top of stacks |
| `[multiplier]` | *number* | Multiplies all values for this serie by the defined number |
| `[colorThresholds]` | *string* | An array of (value, color) objects. For each threshold value, if the Y value is above the threshold, the defined color is used. The format for this parameter is color-thresholds="[{'value': 5, 'color': '#00ff00'},{'value': 10, 'color': '#ffff00'}]" |
| `[subsets]` | *string* | Used when functionY is set to 'QUANTILES' to define the wanted quantile |
| `[subseries]` | *boolean* | An array of subseries. They are used for range, columnrange, and boxplot charts. Each item of the array contains an object like: {"func": "AVG", "yAxis": "myfield"} |
| `[refineOnClickContext]` | *string* | Context name or array of contexts name on which to refine when the series is clicked on. It won't work properly if the fieldX attribute of the parent odsChartQuery is a date or datetime field and if the associated timescale is not one of 'year', 'month', 'day', 'hour', 'minute'. |
| `[refineOnClick[context]ContextField]` | *string* | Name of the field that will be refined for each context |

#### Examples
```html

```

### ods-adv-analysis
Advanced integration (Vega-Lite) for complex charts.

#### Usage
```html

```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsAdvAnalysis` | *string* | This name can be used as the data attribute of the display widgets that support it (e.g. odsAdvTable). |
| `odsAdvAnalysisContext` | *string* | Insert here the name of the context to use. |
| `[odsAdvAnalysisSelect]` | *string* | Type here the query to make. More use cases are available below. The documentation about the ODSQL select clause is available here. This clause will contain the values (i.e., the y-axis in case of a chart). |
| `[odsAdvAnalysisWhere]` | *string* | This parameter allows to filter rows with a combination of expressions. The documentation about the ODSQL where clause is available here. |
| `[odsAdvAnalysisGroupBy]` | *string* | This parameter helps regroup the calculation according to specific criteria. The group-by in this clause can become either y-axis or series in a chart. The documentation about the ODSQL GROUP BY clause is available here. |
| `[odsAdvAnalysisOrderBy]` | *string* | This parameter is used to sort the results of an aggregation using the ASC and DESC keywords (e.g., myField ASC or ). The documentation about the ODSQL ORDER BY clause is available here. |
| `[odsAdvAnalysisLimit]` | *string* | Limits the number of items to return. |

#### Examples
```html
<ods-dataset-context
    context="ctx"
    ctx-domain="https://documentation-resources.huwise.com/"
    ctx-dataset="les-arbres-remarquables-de-paris">
    <div ods-adv-analysis="myData"
        ods-adv-analysis-context="ctx"
        ods-adv-analysis-select="(sum(hauteur_en_m)/count(espece)) as y_axis"
        ods-adv-analysis-where="arrondissement LIKE 'paris'"
        ods-adv-analysis-group-by="espece as x_axis">
        {{myData}}
    </div>
</ods-dataset-context>

<ods-dataset-context
    context="ctx"
    ctx-domain="https://documentation-resources.huwise.com/"
    ctx-dataset="gold-prices">
    <div ods-adv-analysis="myData"
        ods-adv-analysis-context="ctx"
        ods-adv-analysis-select="avg(price) as y_axis"
        ods-adv-analysis-where="date > date'2017'"
        ods-adv-analysis-group-by="month(date) as x_axis, year(date) as series">
        {{myData}}
    </div>
</ods-dataset-context>

<ods-dataset-context
    context="ctx"
    ctx-domain="https://documentation-resources.huwise.com/"
    ctx-dataset="les-arbres-remarquables-de-paris">
    <div ods-adv-analysis="myData"
        ods-adv-analysis-context="ctx"
        ods-adv-analysis-select="count(objectid) as quantite_arbres, AVG(circonference_en_cm) as circonference_moyenne"
        ods-adv-analysis-group-by="arrondissement">
        <ods-adv-table
            data="myData"
            sticky-header="true"
            sticky-first-column="true"
            columns-order="['arrondissement', 'quantite_arbres', 'circonference_moyenne']"
            totals="['quantite_arbres']"
            sort="arrondissement ASC">
        </ods-adv-table>
    </div>
</ods-dataset-context>
```

### ods-gauge
Gauge to display a KPI relative to a target/goal.

#### Usage
```html
<ods-gauge
       display-mode="{string}"
       max="{float}"
       value="{float}">
</ods-gauge>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `displayMode` | *string* | Type of chart: 'circle' or 'bar'<br>(default: circle) |
| `max` | *float* | The maximum value for the gauge<br>(default: 100) |
| `value` | *float* | A number between 0 and the defined max value |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-gauge display-mode="circle" value="33" max="70"></ods-gauge>
  </body>
</html>
```

### ods-calendar
Calendar view for temporal data.

#### Usage
```html
<ods-calendar
       context="{DatasetContext}"
       start-field="{string}"
       end-field="{string}"
       title-field="{string}"
       event-color="{string}"
       tooltip-fields="{string}"
       calendar-view="{string}"
       available-calendar-views="{string}"
       [sync-to-url]="{boolean}">
</ods-calendar>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Dataset Context to use |
| `startField` | *string* | The name of the datetime field to use as event start datetime |
| `endField` | *string* | The name of the datetime field to use as event end datetime |
| `titleField` | *string* | The name of the text field to use as event title |
| `eventColor` | *string* | The color (in hexadecimal form) used for all events<br>(default: #C32D1C) |
| `tooltipFields` | *string* | An ordered, comma-separated list of fields to display in the event tooltip<br>(default: none) |
| `calendarView` | *string* | The default mode for the calendar. The authorized values are 'month', 'agendaWeek', and 'agendaDay'.<br>(default: month) |
| `availableCalendarViews` | *string* | A comma-separated list of available views for the calendar. It must be a sub list of ['month', 'agendaWeek', 'agendaDay'].<br>(default: 'month','agendaWeek','agendaDay') |
| `[syncToUrl]` | *boolean* | When set to true, it persists the calendarView in the page URL. |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="events"
                         events-domain="https://documentation-resources.huwise.com/"
                         events-dataset="evenements-publics-openagenda-extract">
        <ods-calendar context="events"
                      start-field="date_debut"
                      end-field="date_de_fin"
                      title-field="titre"
                      event-color="#333"
                      tooltip-fields="image, latlon, lien, description"></ods-calendar>
    </ods-dataset-context>
  </body>
</html>
```

### ods-color-gradient
Color gradient legend generator (often for maps/charts).

## 3. Maps

> **Role:** Geospatial display.
### ods-map
The map container.

#### Usage
```html
<ods-map
       context="{DatasetContext}"
       location="{string}"
       basemap="{string}"
       min-zoom="{integer}"
       max-zoom="{integer}"
       scroll-wheel-zoom="{boolean}"
       static-map="{boolean}"
       no-refit="{boolean}"
       toolbar-geolocation="{boolean}"
       auto-geolocation="{boolean}"
       toolbar-drawing="{boolean}"
       toolbar-fullscreen="{boolean}"
       display-control="{boolean}"
       display-control-single-layer="{boolean}"
       ods-auto-resize="{boolean}"
       search-box="{boolean}"
       display-legend="{boolean}"
       sync-to-url="{boolean}"
       sync-to-object="{Object}">
</ods-map>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | (mandatory) Dataset Context to use. If the context parameter is managed with odsMapLayer, it should not be configured for odsMap. |
| `location` | *string* | Controls the default location of the map upon initialization. The value must be set under the following format: zoom,latitude,longitude. For example, if you want to have a map centered on Paris, France, you should use 12,48.85218,2.36996. By default, if a location is not specified, the map will try to fit all the displayed data when initializing. |
| `basemap` | *string* | Identifier of the basemap to use by default, as defined in ODSWidgetsConfig.basemaps. By default, the first available basemap will be used. |
| `minZoom` | *integer* | Limits the map to a minimum zoom value. By default, this is defined by the minimum zoom of the basemap.<br>(default: none) |
| `maxZoom` | *integer* | Limits the map to a maximum zoom value. By default, this is defined by the maximum zoom of the basemap.<br>(default: none) |
| `scrollWheelZoom` | *boolean* | When set to true, scrolling the mouse wheel over the map can be used to zoom in or zoom out.<br>(default: true) |
| `staticMap` | *boolean* | When set to true, the map can't be zoomed in/out or moved. Markers are still clickable.<br>(default: false) |
| `noRefit` | *boolean* | By default, the map refits its view whenever the displayed data changes. When set to true, the map stays at the same location.<br>(default: false) |
| `toolbarGeolocation` | *boolean* | When set to true, the "geolocate" button is displayed in the map's toolbar.<br>(default: true) |
| `autoGeolocation` | *boolean* | When set to true, the geolocation, which centers and zooms the map on the user's location, is automatically done upon initialization. autoGeolocation is only available when there is no location parameter set for the widget.<br>Caution: location sharing must be allowed priorly for Firefox users when multiple odsMap widget are set with autoGeolocation=true on the same page.<br>(default: false) |
| `toolbarDrawing` | *boolean* | When set to false, the drawing tools to draw filter areas are not displayed in the map's toolbar.<br>(default: true) |
| `toolbarFullscreen` | *boolean* | When set to false, the "fullscreen" button is not displayed in the map's toolbar.<br>(default: true) |
| `displayControl` | *boolean* | When set to true, displays a control to choose whether groups or single datasets outside groups should be displayed, using toggle buttons.<br>Note: it shouldn't be combined with the usage of showIf on odsMapLayer, as it will lead to inconsistencies in the user interface.<br>(default: false) |
| `displayControlSingleLayer` | *boolean* | When set to true, only one layer is displayed at a time using the control of groups and single datasets display.<br>(default: false) |
| `odsAutoResize` | *boolean* | For more information, see Auto Resize. |
| `searchBox` | *boolean* | When set to true, a search box is displayed on the map so that users can jump to another location through a search or search specific data on the map.<br>(default: false) |
| `displayLegend` | *boolean* | When set to true, a caption is displayed in the bottom right corner of the map.<br>(default: true) |
| `syncToUrl` | *boolean* | When set to true, the settings of the location and basemap parameters are used in the page's URL.<br>(default: none) |
| `syncToObject` | *Object* | An object updated by the map's settings for the location and basemap parameters corresponding to new changes of location and basemap.<br>(default: none) |

#### Examples
```html
<ods-dataset-context context="countries"
                 countries-dataset="natural-earth-countries-110m"
                 countries-domain="https://documentation-resources.huwise.com/">
<ods-map context="countries"
         location="2,41.88759,0.90273"
         basemap="jawg.light"></ods-map>
</ods-dataset-context>
```

### ods-map-layer
A data layer on the map.

#### Usage
```html
<ods-map-layer
       context="{DatasetContext}"
       show-if="{expression}"
       show-zoom-min="{number}"
       show-zoom-max="{number}"
       display="{string}"
       function="{string}"
       expression="{expression}"
       color="{string}"
       border-color="{string}"
       border-size="{number}"
       border-pattern="{string}"
       border-opacity="{number}"
       shape-opacity="{number}"
       point-opacity="{number}"
       line-width="{number}"
       color-categories="{objet}"
       color-categories-other="{string}"
       color-undefined="{string}"
       color-out-of-bounds="{string}"
       color-numeric-ranges="{string}"
       color-numeric-range-min="{number}"
       color-gradient="{string}"
       color-by-field="{string}"
       radius="{number}"
       size="{number}"
       size-min="{number}"
       size-max="{number}"
       size-function="{string}"
       picto="{string}"
       show-marker="{boolean}"
       tooltip-sort="{string}"
       tooltip-disabled="{boolean}"
       caption="{boolean}"
       caption-title="{string}"
       caption-picto-color="{string}"
       caption-picto-icon="{string}"
       title="{string}"
       description="{string}"
       exclude-from-refit="{boolean}"
       refine-on-click-context="{string}"
       refine-on-click-map-field="{string}"
       refine-on-click-context-field="{string}"
       refine-on-click-replace-refine="{boolean}">
</ods-map-layer>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | (mandatory) Dataset Context to use |
| `showIf` | *expression* | AngularJS expression to evaluate: if it evaluates to true, the layer is visible.<br>(default: none) |
| `showZoomMin` | *number* | Makes the layer visible only if the zoom level is superior or equal to the value.<br>(default: none) |
| `showZoomMax` | *number* | Makes the layer visible only if the zoom level is inferior or equal to the value.<br>(default: none) |
| `display` | *string* | Map mode:<br>auto: automatically chooses the best map mode to easily display the data, based on the number of points and type of geometry<br>heatmap: displays the data as a heatmap, i.e. a density of points represented by a color intensity variation. It can also be based on the result of an aggregation function.<br>categories: based on a text field value, categorizes and colors the data<br>choropleth: based on a number field or aggregation, colors the data using a color scale<br>clusters: spatially groups the data in clusters ; each cluster displays the number of points it contains. When at maximum zoom, all points are shown.<br>clustersforced: spatially aggregates the data in clusters ; the number displayed on the cluster is the result of an aggregation function.<br>raw: displays the data directly without clustering or organizing them. This mode should not be used for large datasets (i.e., datasets with more than 5,000 points to display), as it may freeze the user's browser.<br>aggregation: data is aggregated based on a geo shape (e.g., 2 records with the exact same shape associated). By default, the color represents the number of aggregated records, but it can be the result of an aggregation function. This mode supports aggregating the context using a join with another context that contains geometrical shapes: use a joinContext property, and localKey and remoteKey to configure the field names of the local and joined datasets. It is also possible to configure one of the fields from the "remote" dataset, for them to be displayed when the mouse hovers the shapes: use hoverField and the name of a field to do so.<br>(default: auto) |
| `function` | *string* | For the heatmap, choropleth, and clusters modes only–function used to aggregate the data:<br>AVG: average<br>COUNT<br>MIN: minimum<br>MAX: maximum<br>STDDEV: standard deviation<br>SUM<br>(default: none) |
| `expression` | *expression* | Expression used to aggregate the data. This parameter is not required when the function is COUNT.<br>(default: none) |
| `color` | *string* | Color of the displayed shapes and markers<br>(default: none) |
| `borderColor` | *string* | Color of the shapes' borders<br>(default: white) |
| `borderSize` | *number* | The width of the shapes' borders, in pixels<br>(default: 1) |
| `borderPattern` | *string* | Pattern of the shapes' borders: |
| `solid` | *long-dashes* | medium-dashes<br>short-dashes<br>dots<br>short-dot<br>short-dot-dot<br>medium-short<br>(default: solid) |
| `borderOpacity` | *number* | Opacity of the shapes' borders. The value must be between 0 (transparent) and 1 (opaque).<br>(default: 1) |
| `shapeOpacity` | *number* | Opacity of the shapes. The value must be between 0 (transparent) and 1 (opaque).<br>(default: 0.5) |
| `pointOpacity` | *number* | Opacity of the markers. The value must be between 0 (transparent) and 1 (opaque).<br>(default: 1) |
| `lineWidth` | *number* | The width of the lines, in pixels. Only applicable for "line" type shapes.<br>(default: 5) |
| `colorCategories` | *objet* | For the categories mode only–object that links textual values and colors (e.g., {'Paris': '#FF0000', 'Nantes: '#00FF00'}).<br>(default: none) |
| `colorCategoriesOther` | *string* | For the categories mode only–default color for values that were not originally taken into account by the color-categories object.<br>(default: none) |
| `colorUndefined` | *string* | For the choropleth mode only–default color for the undefined values.<br>(default: none) |
| `colorOutOfBounds` | *string* | For the choropleth mode only–default color for values out of the expected color-numeric-ranges scale.<br>(default: none) |
| `colorNumericRanges` | *string* | For the choropleth mode only–color scale used (e.g., {'0': '#FF0000', '1': '#FFFF00'}). The key is the upper bound used for this color (e.g., still using the previous example, it would be #FF0000 until 0, then #FFFF00 until 1, etc.)<br>(default: none) |
| `colorNumericRangeMin` | *number* | For the choropleth mode only–minimum bound used. Any value below that bound will be considered out of the scale, and will use the color of the color-out-of-bounds parameter.<br>(default: none) |
| `colorGradient` | *string* | For the heatmap mode only–object that links upper numeric bounds and colors (e.g., {0.2: '#FF0000', 1: '#00FF00'})<br>(default: none) |
| `colorByField` | *string* | For categories and choropleth modes only - Field used to choose the color<br>(default: none) |
| `radius` | *number* | For the heatmap mode only–width of the perimeter<br>(default: 4) |
| `size` | *number* | For markers, 7 for pictograms–size of the markers<br>(default: 4) |
| `sizeMin` | *number* | For the clusters mode only–minimum size of the clusters<br>(default: 3) |
| `sizeMax` | *number* | For the clusters mode only–maximum size of the clusters<br>(default: 5) |
| `sizeFunction` | *string* | For the clusters mode only–calculation function of the clusters size: |
| `linear` | *log (logarithmic)* | (default: none) |
| `picto` | *string* | Pictogram used for the markers<br>(default: none) |
| `showMarker` | *boolean* | When set to true, displays a marker around the pictogram.<br>(default: none) |
| `tooltipSort` | *string* | Identifier of the field used to sort tooltips that represent several records for the same point or shape.<br>Note that - before the name of the sorting method indicates that the sorting will be descending instead of ascending.<br>By default, numeric fields are sorted in decreasing order, date and datetime are sorted chronologically, and text fields are sorted alphanumerically. |
| `tooltipDisabled` | *boolean* | When set to true, clicking on a point or shape does not display the associated tooltip.<br>(default: none) |
| `caption` | *boolean* | When set to true, displays a caption for the map layer in the bottom right corner of the map.<br>(default: none) |
| `captionTitle` | *string* | Title of the map layer caption.<br>(default: none) |
| `captionPictoColor` | *string* | Color used for the caption's pictogram<br>(default: none) |
| `captionPictoIcon` | *string* | Pictogram used in the caption<br>(default: none) |
| `title` | *string* | Title used in the map layer's control selection<br>(default: none) |
| `description` | *string* | Description used in the map layer's control selection<br>(default: none) |
| `excludeFromRefit` | *boolean* | When set to true, the calculation that rezooms the map when filters or data change does not take the map layer into account.<br>(default: none) |
| `refineOnClickContext` | *string* | Name, or list of names separated by commas ([ctx1, ctx2]) of contexts that should be refined when clicking on a point or shape of the map layer.<br>(default: none) |
| `refineOnClickMapField` | *string* | (or refine-on-click-CONTEXTNAME-map-field if more than one context) - Field of the map layer that is used to retrieve the value used for the refine<br>(default: none) |
| `refineOnClickContextField` | *string* | (or refine-on-click-CONTEXTNAME-context-field if more than one context) - Field used in the context of the refine (refine.FIELDNAME=VALUE)<br>(default: none) |
| `refineOnClickReplaceRefine` | *boolean* | (or refine-on-click-CONTEXTNAME-replace-refine if more than one context) - When set to true, each click replaces the previous refine instead of adding to it.<br>(default: none) |

#### Examples
```html
<ods-dataset-context context="genderequalityineurope"
                 genderequalityineurope-dataset="gender-equality-in-europe"
                 genderequalityineurope-domain="https://documentation-resources.huwise.com/">
<ods-map no-refit="true"
         scroll-wheel-zoom="false"
         display-control="false"
         search-box="false"
         toolbar-fullscreen="true"
         toolbar-geolocation="true"
         location="2,36.19117,-6.26602">
    <ods-map-layer context="genderequalityineurope"
                   color-numeric-ranges="{'43.1':'#AAC3DD','50.9':'#89A0CA','58.7':'#687DB7','66.5':'#475AA4','74.3':'#263892','39.2':'#BBD5E7','47.0':'#99B2D4','54.8':'#788FC1','62.6':'#576CAE','70.4':'#36499B'}"
                   color-undefined="#F8B334"
                   color-out-of-bounds="#1BA566"
                   color-by-field="general_index"
                   color-numeric-range-min="35.3"
                   display="choropleth"
                   shape-opacity="0.5"
                   point-opacity="1"
                   border-color="#FFFFFF"
                   border-opacity="1"
                   border-size="1"
                   border-pattern="solid"></ods-map-layer>
</ods-map>
</ods-dataset-context>

<ods-map>
    <ods-map-layer context="mycontext" color="#FF0000" display="clusters"></ods-map-layer>
    <ods-map-layer context="mycontext2" display="heatmap"></ods-map-layer>
    <ods-map-layer context="mycontext3" display="raw" color="#0000FF"></ods-map-layer>
</ods-map>

<ods-map>
    <!-- Display a heatmap of the average value -->
    <ods-map-layer context="mycontext" display="heatmap" expression="value" function="AVG"></ods-map-layer>
</ods-map>

<ods-map>
    <ods-map-layer context="mycontext" color="#FF0000" display="clusters"></ods-map-layer>
    <ods-map-layer context="mycontext2" display="heatmap" show-if="showHeatmap"></ods-map-layer>
</ods-map>

<ods-map>
    <!-- This layer is only visible up to zoom 8 -->
    <ods-map-layer context="mycontext1" show-zoom-max="8"></ods-map-layer>
    <!-- This layer appears between zoom 9 and 14 -->
    <ods-map-layer context="mycontext2" show-zoom-min="9" show-zoom-max="14"></ods-map-layer>
    <!-- This layer is visible starting at zoom 15 -->
    <ods-map-layer context="mycontext3" show-zoom-min="15"></ods-map-layer>
</ods-map>

<ods-map location="12,48.86167,2.34146">
    <ods-map-layer context="mycontext">
        <div>my value is: {{record.fields.myvalue}}</div>
    </ods-map-layer>
</ods-map>

<ods-map>
    <ods-map-layer context="mycontext" tooltip-disabled="true"></ods-map-layer>
</ods-map>

<ods-map>
    <!-- Reverse sort on 'field' -->
    <ods-map-layer context="mycontext" tooltip-sort="-field"></ods-map-layer>
</ods-map>

<ods-map>
    <ods-map-layer context="mycontext" refine-on-click-context="mycontext2"></ods-map-layer>
    <ods-map-layer context="mycontext3" refine-on-click-context="[mycontext4, mycontext5]"></ods-map-layer>
</ods-map>

<ods-map>
    <ods-map-layer context="mycontext"
                   refine-on-click-context="[mycontext, mycontext2]"
                   refine-on-click-mycontext-map-field="field1"
                   refine-on-click-mycontext-context-field="field2"
                   refine-on-click-mycontext2-map-field="field3"
                   refine-on-click-mycontext2-context-field="field4"></ods-map-layer>
</ods-map>
```

### ods-map-layer-group
Groups multiple layers (to toggle on/off).

#### Usage
```html
<ods-map-layer-group
       title="{string}"
       description="{string}"
       picto-color="{string}"
       picto-icon="{string}"
       displayed="{boolean}">
</ods-map-layer-group>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `title` | *string* | (mandatory) Title of the group of layers |
| `description` | *string* | Description of the group of layers<br>(default: none) |
| `pictoColor` | *string* | Color of the pictogram for the group of layers', in the following format: #000000<br>(default: #000000) |
| `pictoIcon` | *string* | Name of pictogram for the group of layers<br>(default: none) |
| `displayed` | *boolean* | When set to true, the group of layers is displayed by default.<br>(default: true) |

#### Examples
```html
<ods-dataset-context context="under100000,under500000,greaterthan500000"
             under100000-dataset="doc-geonames-cities-5000"
             under100000-parameters="{'q.population':' population > 0 AND population < 100000'}"
             under100000-domain="https://documentation-resources.huwise.com/"
             under500000-dataset="doc-geonames-cities-5000"
             under500000-parameters="{'q.population':' population >= 100000 AND population < 500000'}"
             under500000-domain="https://documentation-resources.huwise.com/"
             greaterthan500000-dataset="doc-geonames-cities-5000"
             greaterthan500000-parameters="{'q.population':'population >= 500000'}"
             greaterthan500000-domain="https://documentation-resources.huwise.com/">
<ods-map no-refit="true"
     scroll-wheel-zoom="false"
     display-control="true"
     search-box="false"
     toolbar-fullscreen="true"
     toolbar-geolocation="true"
     location="2,22.59373,2.8125">
<ods-map-layer-group>
    <ods-map-layer context="under100000"
                   color="#FA8C44"
                   picto="ods-circle"
                   show-marker="true"
                   display="auto"
                   shape-opacity="0.5"
                   point-opacity="1"
                   border-color="#FFFFFF"
                   border-opacity="1"
                   border-size="1"
                   border-pattern="solid"
                   caption="true"
                   caption-picto-color="#FA8C44"
                   title="Cities with less than 100,000 inhabitants"
                   size="4"
                   size-min="3"
                   size-max="5"
                   size-function="linear"></ods-map-layer>
</ods-map-layer-group>
<ods-map-layer-group>
    <ods-map-layer context="under500000"
                   color="#93117E"
                   picto="ods-circle"
                   show-marker="true"
                   display="auto"
                   shape-opacity="0.5"
                   point-opacity="1"
                   border-color="#FFFFFF"
                   border-opacity="1"
                   border-size="1"
                   border-pattern="solid"
                   caption="true"
                   caption-picto-color="#93117E"
                   title="Cities with a population beetween 100,000 & 500,000 inhabitants"
                   size="4"
                   size-min="3"
                   size-max="5"
                   size-function="linear"></ods-map-layer>
</ods-map-layer-group>
<ods-map-layer-group>
    <ods-map-layer context="greaterthan500000"
                   color="#CDBCD9"
                   show-marker="true"
                   display="auto"
                   shape-opacity="0.5"
                   point-opacity="1"
                   border-color="#FFFFFF"
                   border-opacity="1"
                   border-size="1"
                   border-pattern="solid"
                   caption="true"
                   caption-picto-color="#CDBCD9"
                   title="Cities with more than 500,000 inhabitants"
                   size="4"
                   size-min="3"
                   size-max="5"
                   size-function="linear"></ods-map-layer>
</ods-map-layer-group>
</ods-map>
</ods-dataset-context>
```

### ods-geotooltip
Tooltip displayed when clicking a map point.

#### Usage
```html
<ods-geotooltip
       coords="{Array|string}"
       geojson="{Object}"
       record="{Object}"
       width="{number}"
       height="{number}"
       delay="{number}">
</ods-geotooltip>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `coords` | *Array* | string<br>Coordinates of a point to display in the tooltip; either an array of two numbers as [latitude, longitude], or a string under the form of "latitude,longitude". If you use a string, surround it with simple quotes to ensure Angular treats it as a string. If you are working with a record (e.g., using odsResultEnumerator), you can directly use the content of a geo_point_2d field.<br>(default: none) |
| `geojson` | *Object* | GeoJSON object of a shape to display in the tooltip. If you are working with a record (e.g., using odsResultEnumerator), you can directly use the content of a geo_shape field.<br>(default: none) |
| `record` | *Object* | A record object (e.g., from odsResultEnumerator) from which the geometry will be taken (this is the geometry property of the record)<br>(default: none) |
| `width` | *number* | Width of the tooltip, in pixels<br>(default: 200) |
| `height` | *number* | Height of the tooltip, in pixels<br>(default: 200) |
| `delay` | *number* | Delay before the tooltip appears on hover, in milliseconds<br>(default: 500) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <!-- Display specific values -->
    <p>
        <ods-geotooltip coords="'48.858093,2.294694'">Nice place</ods-geotooltip>
    </p>
    <p>
        <ods-geotooltip coords="[48.841601, 2.284822]">Nice people</ods-geotooltip>
    </p>
    
    <ods-dataset-context context="events"
                         events-domain="https://documentation-resources.huwise.com/"
                         events-dataset="evenements-publics-openagenda-extract">
        <!-- Display values from records -->
        <ods-result-enumerator context="events" max="1">
            <div>
                <!-- Using the value from a field with a "geo_point_2d" type -->
                <ods-geotooltip coords="item.fields.latlon">Location</ods-geotooltip>
                <!-- Directly passing a record -->
                <ods-geotooltip record="item">Same location</ods-geotooltip>
            </div>
        </ods-result-enumerator>
    </ods-dataset-context>
  </body>
</html>
```

### ods-legend
Legend for the map (or sometimes charts).

#### Usage
```html
<ods-legend
       color-gradient="{object}"
       title="{string}"
       subtitle="{string}"
       no-value-color="{string}"
       decimal-precision="{integer}"
       display="{string}">
</ods-legend>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `colorGradient` | *object* | An object providing colors, values, and a range of value. It also provides the number of classes for the steps display mode. |
| `title` | *string* | Legend title |
| `subtitle` | *string* | Legend sub-title<br>(default: '') |
| `noValueColor` | *string* | Displays another step or square with the provided default color. The authorized values are any HTML color code.<br>(default: undefined) |
| `decimalPrecision` | *integer* | Sets the decimal values precision.<br>(default: 0) |
| `display` | *string* | Display mode. The authorized values are 'steps' and 'linear'.<br>(default: linear) |

#### Examples
```html
<ods-dataset-context context="regions,population"
                     regions-dataset="regions-et-collectivites-doutre-mer-france"
                     regions-domain="https://documentation-resources.huwise.com/"
                     regions-parameters="{'q':'NOT (guadeloupe OR mayotte OR guyane OR martinique OR reunion)',
                                         'disjunctive.reg_name':true}"
                     population-dataset="populations-legales-communes-et-arrondissements-municipaux-france"
                     population-parameters="{'disjunctive.reg_name':true}"
                     population-domain="https://documentation-resources.huwise.com/">
 
    <div ods-color-gradient="colorgradient"
         ods-color-gradient-context="population"
         ods-color-gradient-x="reg_name"
         ods-color-gradient-serie="SUM(com_arm_pop_tot)"
         ods-color-gradient-high="rgb(20, 33, 96)"
         ods-color-gradient-low="rgb(180, 197, 241)"
         ods-color-gradient-nb-classes="4">
 
        <ods-map location="5,46.50595,3.40576">
            <ods-map-layer context="regions"
                           color-categories="colorgradient['colors']"
                           color-by-field="reg_name"
                           color-categories-other="lightgrey"
                           display="categories"
                           shape-opacity="0.85"
                           title="Sum of cities population">
            </ods-map-layer>
        </ods-map>
 
        <ods-legend title="Population by region"
                    color-gradient="colorgradient"
                    display="steps"
                    decimal-precision="0"
                    subtitle="Cities population dataset - 2019"></ods-legend>
        <ods-legend title="A linear alternative"
                    color-gradient="colorgradient"
                    display="linear"
                    no-value-color="lightgrey"
                    subtitle="With default color"></ods-legend>
    </div>
</ods-dataset-context>
```

### ods-geo-navigation
Navigation tools (zoom, user location).

#### Usage
```html
<ods-geo-navigation
       context="{CatalogContext}"
       min-level="{number}"
       max-level="{number}"
       default-filter="{string}"
       ascending-filter="{boolean}">
</ods-geo-navigation>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog context to use. |
| `minLevel` | *number* | Highest level available for navigation (countries are 10, other levels depend on the country) |
| `maxLevel` | *number* | Lowest level available for navigation (countries are 10, other levels depend on the country). If not set, the user will be able to navigate to the lowest available level.<br>(default: none) |
| `defaultFilter` | *string* | Path of Geographic References leading to the filter's starting point (e.g. world/world_fr/fr_40_52). |
| `ascendingFilter` | *boolean* | When set to true, the "Display all datasets that include current selection" (ascending filter) option will be active by default.<br>(default: false) |

#### Examples
```html

```

## 4. Lists & Tables (Data Display)

> **Role:** Display lists of records (rows) or iterations.
### ods-table
Classic data table (rows/columns).

#### Usage
```html
<ods-table
       context="{DatasetContext}"
       displayed-fields="{string}">
</ods-table>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Dataset Context to use |
| `displayedFields` | *string* | A comma-separated list of fields to display. By default, all the available fields are displayed.<br>(default: all) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="commute"
                         commute-domain="https://documentation-resources.huwise.com/"
                         commute-dataset="average-commute-time-by-county">
        <ods-table context="commute"></ods-table>
    </ods-dataset-context>
  </body>
</html>
```

### ods-adv-table
Advanced table (often for edition or complex displays).

#### Usage
```html
<ods-adv-table
       data="{array}"
       [columns-order]="{array}"
       [columns-options]="{object}"
       [sort]="{string}"
       [totals]="{array}"
       sticky-header="{boolean}"
       sticky-first-column="{boolean}">
</ods-adv-table>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `data` | *array* | The input array of value which feeds the table. |
| `[columnsOrder]` | *array* | An array of strings representing the columns' order. |
| `[columnsOptions]` | *object* | An object representing the formatting to apply on the columns. Two options are available: label is used to rename the column's header and decimals to set the number of decimals on each cell of the column (e.g., { label: 'New name', decimals: 2 }). |
| `[sort]` | *string* | Name of the column to sort on, following by the suffix ASC or DESC (e.g., columnName ASC). |
| `[totals]` | *array* | An array of strings containing the names of the columns whose totals must be calculated. |
| `stickyHeader` | *boolean* | When set to true, the header will be fixed at the top of the table.<br>(default: false) |
| `stickyFirstColumn` | *boolean* | When set to true, the first column will be fixed on the left side of the table.<br>(default: false) |

#### Examples
```html
<div ng-init="pets = [{ species: 'dog', name: 'Rex'}, { species: 'cat', name: 'Felix'}, { species: 'Mouse', name: 'Pikachu'}, { species: 'Owl', name: 'Hedwig'}]">
    <ods-adv-table
        data="pets"
        columns-order="['species', 'name']">
    </ods-adv-table>
</div>

<ods-dataset-context
    context="ctx"
    ctx-domain="https://documentation-resources.huwise.com/"
    ctx-dataset="les-arbres-remarquables-de-paris">
    <div ods-adv-analysis="data"
        ods-adv-analysis-context="ctx"
        ods-adv-analysis-select="count(objectid) as count"
        ods-adv-analysis-where="arrondissement like 'PARIS'"
        ods-adv-analysis-group-by="espece, genre, arrondissement, hauteur_en_m">
        <ods-adv-table
            data="data"
            sort="espece ASC"
            totals="['count']"
            columns-order="['espece', 'count', 'genre', 'arrondissement', 'hauteur_en_m']"
            columns-options="{
                espece: {
                    label: 'The species',
                },
                count: {
                    decimals: 0,
                    label: '#',
                },
                genre: {
                    label: 'The genus',
                },
                arrondissement: {
                    label: 'The district',
                },
                hauteur_en_m: {
                    decimals: 2,
                    label: 'The height (in meters)',
                },
            }"
            sticky-header="true"
            sticky-first-column="true">
        </ods-adv-table>
    </div>
</ods-dataset-context>
```

### ods-cross-table
Pivot table.

#### Usage
```html
<ods-cross-table
       context="{DatasetContext}"
       rows="{string}"
       column="{string}"
       serie-xxx-label="{string}"
       serie-xxx-func="{string}"
       serie-xxx-expr="{string}"
       repeat-row-headers="{boolean}"
       display-intermediary-results="{boolean}"
       number-precision="{integer}">
</ods-cross-table>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Dataset Context from which data is extracted |
| `rows` | *string* | A comma-separated list of field names which will be used for row headers' values. These fields must all be facets. |
| `column` | *string* | Name of the field which will be used for column header's values. This field must be a facet. |
| `serieXxxLabel` | *string* | Label of the series, which will be displayed as column header (Xxx being the name of the series). |
| `serieXxxFunc` | *string* | Function (SUM, AVG, COUNT, etc.) used to aggregate the series analysis (Xxx being the name of the series) |
| `serieXxxExpr` | *string* | Name of the field used for the series analysis (Xxx being the name of the series) |
| `repeatRowHeaders` | *boolean* | Controls whether to repeat the row headers on each line or not.<br>(default: false) |
| `displayIntermediaryResults` | *boolean* | Controls whether to display intermediary subtotals, subaverages, etc.<br>(default: false) |
| `numberPrecision` | *integer* | The number of decimals to display for numeric values<br>(default: 3) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="trees"
                         trees-dataset="les-arbres-remarquables-de-paris"
                         trees-domain="https://documentation-resources.huwise.com/">
         <ods-cross-table context="trees"
                          rows="arrondissement"
                          column="espece"
                          serie-height-label="Average height"
                          serie-height-func="AVG"
                          serie-height-expr="hauteur_en_m"></ods-cross-table>
     </ods-dataset-context>
  </body>
</html>
```

### ods-results
The standard iterator (like an `ng-repeat`) for custom HTML.

#### Usage
```html
<ANY ods-results="{string}"
     ods-results-context="{CatalogContext|DatasetContext}"
     ods-results-max="{number}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsResults` | *string* | Variable name to use<br>(default: results) |
| `odsResultsContext` | *CatalogContext* | DatasetContext<br>Catalog Context or Dataset Context to use |
| `odsResultsMax` | *number* | Maximum number of results to show. The value can be changed dynamically using a variable.<br>(default: 10) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="tree"
                         tree-dataset="les-arbres-remarquables-de-paris"
                             tree-domain="https://documentation-resources.huwise.com/">
        <p ods-results="items" ods-results-context="tree" ods-results-max="10">
            Total number of trees : {{ tree.nhits }}
        </p>
    </ods-dataset-context>
  </body>
</html>
```

### ods-result-enumerator
Simplified iterator.

#### Usage
```html
<ods-result-enumerator
       context="{CatalogContext|DatasetContext}"
       max="{number}"
       show-hits-counter="{boolean}"
       show-pagination="{boolean}">
</ods-result-enumerator>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | DatasetContext<br>Catalog Context or Dataset Context to use |
| `max` | *number* | Maximum number of results to show. The value can be changed dynamically using a variable.<br>(default: 10) |
| `showHitsCounter` | *boolean* | Displays the number of hits (search results). This is the number of results available on the API, not the number of results displayed in the widget.<br>(default: false) |
| `showPagination` | *boolean* | Displays a pagination block below the results to be able to browse them all.<br>(default: false) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="example"
                         example-domain="https://data.huwise.com">
        <ul>
            <ods-result-enumerator context="example">
                <li>
                    <strong>{{item.metas.title}}</strong>
                    (<a ng-href="{{context.domainUrl + '/explore/dataset/' + item.datasetid + '/'}}" target="_blank">{{item.datasetid}}</a>)
                </li>
            </ods-result-enumerator>
        </ul>
    </ods-catalog-context>
  </body>
</html>
```

### ods-infinite-scroll-results
List with infinite loading (scroll).

#### Usage
```html
<ANY ods-infinite-scroll-results
     ods-results-context="{CatalogContext|DatasetContext}"
     scroll-top-when-refresh="{boolean}"
     list-class="{string}"
     result-class="{string}"
     [no-results-message]="{string}"
     [no-more-results-message]="{string}"
     [no-data-message]="{string}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsResultsContext` | *CatalogContext* | DatasetContext<br>Catalog Context or Dataset Context to use |
| `scrollTopWhenRefresh` | *boolean* | If the context parameters change (which will probably change the results), the widget scrolls to the top of the window.<br>(default: false) |
| `listClass` | *string* | A class (or classes) that will be applied to the list of result<br>(default: none) |
| `resultClass` | *string* | A class (or classes) that will be applied to each result<br>(default: none) |
| `[noResultsMessage]` | *string* | A sentence that will be displayed if there are no results |
| `[noMoreResultsMessage]` | *string* | A sentence that will be displayed if there are no more results to fetch |
| `[noDataMessage]` | *string* | A sentence that will be displayed if the context has no content at all |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="example"
                         example-domain="https://hub.huwise.com/">
        <ul>
            <ods-infinite-scroll-results context="example">
                <li>
                    <strong>{{item.metas.title}}</strong>
                    (<a ng-href="{{context.domainUrl + '/explore/dataset/' + item.datasetid + '/'}}" target="_blank">{{item.datasetid}}</a>)
                </li>
            </ods-infinite-scroll-results>
        </ul>
    </ods-catalog-context>
  </body>
</html>
```

### ods-media-gallery
Automatic image gallery.

#### Usage
```html
<ods-media-gallery
       context="{DatasetContext}"
       displayed-fields="{string}"
       image-fields="{string}"
       [ods-widget-tooltip]="{string}"
       [ods-auto-resize]="{boolean}"
       [refine-on-click]="{boolean}">
</ods-media-gallery>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Dataset Context to use |
| `displayedFields` | *string* | A comma-separated list of fields to display in the details for each thumbnail. If no value is specified, the options configured for the dataset are used or all fields if nothing configured.<br>(default: all) |
| `imageFields` | *string* | A comma-separated list of fields to display in the gallery as thumbnails. If no value is specified, the options configured for the dataset are used or all media fields if nothing is configured.<br>(default: all) |
| `[odsWidgetTooltip]` | *string* | For more information, see Widget Tooltip. |
| `[odsAutoResize]` | *boolean* | For more information, see Auto Resize. |
| `[refineOnClick]` | *boolean* | For more information, see Refine on click. This option takes precedence over the widget tooltip. |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="affiches"
                         affiches-domain="https://documentation-resources.huwise.com/"
                         affiches-dataset="affiches-anciennes">
        <ods-media-gallery context="affiches" ods-auto-resize ods-widget-tooltip>
            <h5 id="example_source_my-custom-tooltip">My custom tooltip</h5>
            {{ getRecordTitle(record) }}
        </ods-media-gallery>
    </ods-dataset-context>
  </body>
</html>
```

### ods-slideshow
Carousel for images/data.

#### Usage
```html
<ods-slideshow
       context="{DatasetContext}"
       image-field="{string}"
       [title-fields]="{string}"
       [domain-url]="{string}">
</ods-slideshow>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Dataset Context to use |
| `imageField` | *string* | The name of the field containing the image |
| `[titleFields]` | *string* | A comma-separated list of field names to display as comma-separated values in the title |
| `[domainUrl]` | *string* | The URL of the domain |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="affiches"
                         affiches-domain="https://documentation-resources.huwise.com/"
                         affiches-dataset="affiches-anciennes">
        <ods-slideshow context="affiches"
                       image-field="image"
                       title-fields="titre"
                       style="height: 300px">
            <strong>{{ record.fields.titre }}</strong> <br>
        </ods-slideshow>
    </ods-dataset-context>
  </body>
</html>
```

### ods-record-image
Helper to display the image of a specific record.

#### Usage
```html
<ods-record-image
       context="{DatasetContext}"
       record="{Object}"
       field="{string}"
       domain-url="{string}">
</ods-record-image>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Dataset Context to use |
| `record` | *Object* | Record to take the image from |
| `field` | *string* | (mandatory) Field to use. |
| `domainUrl` | *string* | The base URL of the domain where the dataset can be found. By default, the current domain is used.<br>(default: none) |

#### Examples
```html
* **"Catalog" Widgets (Specific Lists):**
    * `ods-last-datasets-feed`
```

#### Usage
```html
<ods-last-datasets-feed
       context="{CatalogContext}">
</ods-last-datasets-feed>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog Context to use |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="example" example-domain="hub.huwise.com">
        <ods-last-datasets-feed context="example"></ods-last-datasets-feed>
    </ods-catalog-context>
  </body>
</html>

  * `ods-last-reuses-feed`
```

#### Usage
```html
<ods-last-reuses-feed
       context="{CatalogContext}"
       max="{number}"
       external-links="{boolean}">
</ods-last-reuses-feed>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog Context to use |
| `max` | *number* | Maximum number of reuses to show<br>(default: 5) |
| `externalLinks` | *boolean* | Clicking on the reuses' titles or images will directly redirect to the reuse. Otherwise, by default, it will redirect to the dataset.<br>(default: false) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="public" public-domain="https://hub.huwise.com">
        <ods-last-reuses-feed context="public"></ods-last-reuses-feed>
    </ods-catalog-context>
  </body>
</html>

  * `ods-most-popular-datasets`
```

#### Usage
```html
<ods-most-popular-datasets
       context="{CatalogContext}"
       max="{integer}"
       order-by="{string}">
</ods-most-popular-datasets>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog Context to use. |
| `max` | *integer* | Number of datasets to show in the list.<br>(default: 5) |
| `orderBy` | *string* | List order. Datasets can be sorted by most downloaded or popularity. The authorized values are downloads and popularity.<br>(default: downloads) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="example"
                         example-domain="data.huwise.com">
        <ods-most-popular-datasets context="example"></ods-most-popular-datasets>
    </ods-catalog-context>
  </body>
</html>

  * `ods-most-used-themes`
```

#### Usage
```html
<ods-most-used-themes
       context="{CatalogContext}">
</ods-most-used-themes>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog Context to use |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="example" example-domain="data.huwise.com">
        <ods-most-used-themes context="example"></ods-most-used-themes>
    </ods-catalog-context>
  </body>
</html>

  * `ods-top-publishers`
```

#### Usage
```html
<ods-top-publishers
       context="{CatalogContext}">
</ods-top-publishers>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog Context to use |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="example" example-domain="data.huwise.com">
        <ods-top-publishers context="example"></ods-top-publishers>
    </ods-catalog-context>
  </body>
</html>

  * `ods-theme-boxes`
```

#### Usage
```html
<ods-theme-boxes
       context="{CatalogContext}">
</ods-theme-boxes>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog Context to pull the theme list from |

#### Examples
```html
* `ods-reuses`
```

#### Usage
```html
<ods-reuses
       context="{CatalogContext}">
</ods-reuses>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | Catalog Context to use |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="paris" paris-domain="https://opendata.paris.fr">
        <ods-reuses context="paris"></ods-reuses>
    </ods-catalog-context>
  </body>
</html>
```

## 5. Filters & Interactions (Refining)

> **Role:** Allow the user to modify the context (filter).
### ods-facets
List of facets (sidebar filters).

#### Usage
```html
<ods-facets
       context="{DatasetContext}"
       name="{string}"
       title="{string}"
       sort="{string}"
       visible-items="{number}"
       hide-if-single-category="{boolean}"
       hide-category-if="{string}"
       disjunctive="{boolean}"
       timerange-filter="{boolean}"
       context="{string}"
       value-search="{string}"
       refine-also="{DatasetContext|CatalogContext|DatasetContext[]|CatalogContext[]}"
       [context-name]-facet-name="{string}">
</ods-facets>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | (mandatory) Catalog Context or Dataset Context to use |
| `name` | *string* | (mandatory) Name of the field the filter is based on |
| `title` | *string* | Title to display above the filter<br>(default: none) |
| `sort` | *string* | Sorting method used on categories:<br>count or -count to sort by number of items in each category<br>num or -num to sort by the name of category, if it is a number<br>alphanum or -alphanum to sort by the name of the category<br>Note: the - character before the name of the sorting method indicates that values will be sorted in descending order instead of ascending order.<br>Configuring a specific order is also possible, by setting a list of value: ['value1', 'value2'].<br>(default: -count) |
| `visibleItems` | *number* | Number of categories to show. If there are more categories for the filter, they are collapsed by default, but can be expanded by clicking on a "more" link.<br>(default: 6) |
| `hideIfSingleCategory` | *boolean* | When set to true, hides filters if only one category to refine on is available.<br>(default: false) |
| `hideCategoryIf` | *string* | AngularJS expression to evaluate: if it evaluates to true, the category is displayed. In the expression, the following elements can be used:<br>category.name (value of the category)<br>category.path (complete path to the category, including hierarchical levels)<br>category.state (refined, excluded, or displayed)<br>(default: none) |
| `disjunctive` | *boolean* | When set to true, the filter is in disjunctive mode, which means that other available values can also be selected after a first value is selected. All selected values are combined as "or". For example, after clicking "red", "green" and "blue" can also be clicked. The resulting values can be green, red, or blue.<br>Note: this parameter is directly related to the schema of the dataset. For this parameter to work properly, the field must allow multiple selections in filters. For more information, see Defining a dataset schema).<br>(default: false) |
| `timerangeFilter` | *boolean* | When set to true, an option to filter using a time range is displayed above the categories. This parameter only works for date and datetime fields and must be used with a context (see context parameter).<br>(default: false) |
| `context` | *string* | Name of the context to refine on. This parameter is mandatory for the timerangeFilter parameter.<br>(default: none) |
| `valueSearch` | *string* | When set to true, a search box is displayed above the categories to search within the available categories. If suggest, the matching categories are not displayed until there is at least one character typed into the search box, effectively making it into a suggest-like search box.<br>(default: none) |
| `refineAlso` | *DatasetContext* | CatalogContext<br>DatasetContext[]<br>CatalogContext[]<br>Enables the widget to apply its refinements on other contexts, e.g., for contexts which share a common data. The value of this parameter should be the name of another context or a list of contexts.<br>(default: none) |
| `[contextName]FacetName` | *string* | Name of the facet in one of the other contexts, defined through the refineAlso parameter, that the original facet should be mapped on. [contextName] must be replaced with the name of that other context.<br>(default: Current facet's name) |

#### Examples
```html
<ods-dataset-context context="events"
                     events-domain="https://documentation-resources.huwise.com/"
                     events-dataset="evenements-publics-openagenda-extract">
    <div class="row-fluid">
        <div class="span4">
            <ods-facets context="events">
                <ods-facet name="date_mise_a_jour" title="Date"></ods-facet>
                <h5 id="example_source_-tags-">
                    <i class="icon-tags"></i> Tags
                </h5>
                <ods-facet name="mots_cles"><div ng-non-bindable>
                        {{category.name}}
                    </div>
                </ods-facet>
            </ods-facets>
        </div>
        <div class="span8">
            <ods-map context="events"></ods-map>
        </div>
    </div>
</ods-dataset-context>

<ods-dataset-context context="geonamescities, countries"
                     geonamescities-domain="https://documentation-resources.huwise.com/"
                     geonamescities-dataset="doc-geonames-cities-5000"
                     countries-domain="https://documentation-resources.huwise.com/"
                     countries-dataset="natural-earth-countries-110m">
    <ods-facets context="geonamescities">
          <ods-facet name="country_code"
                     refine-also="[countries]"
                     countries-facet-name="sovereignt"></ods-facet>
    </ods-facets>
</ods-dataset-context>
```

### ods-facet-results
Display of facet results.

#### Usage
```html
<ANY ods-facet-results="{string}"
     ods-facet-results-context="{CatalogContext|DatasetContext}"
     ods-facet-results-facet-name="{string}"
     ods-facet-results-sort="{string}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsFacetResults` | *string* | Variable name to use<br>(default: results) |
| `odsFacetResultsContext` | *CatalogContext* | DatasetContext<br>Catalog Context or Dataset Context to use |
| `odsFacetResultsFacetName` | *string* | Name of the facet to enumerate |
| `odsFacetResultsSort` | *string* | Sorting method used on categories:<br>count or -count to sort by number of items in each category<br>num or -num to sort by the name of category, if it is a number<br>alphanum or -alphanum to sort by the name of the category<br>Note: the - character before the name of the sorting method indicates that values will be sorted in descending order instead of ascending order.<br>(default: count) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="catalog"
                         catalog-domain="documentation-resources">
        <label>Select a facet:</label>
        <select ng-model="userchoice">
            <option ng-repeat="item in items"
                    ods-facet-results="items"
                    ods-facet-results-context="catalog"
                    ods-facet-results-facet-name="publisher"
                    value="{{item.name}}">{{item.name}}</option>
        </select>
    </ods-catalog-context>
  </body>
</html>
```

### ods-filter-summary
Summary of active filters + reset button.

#### Usage
```html
<ods-filter-summary
       context="{CatalogContext|DatasetContext|CatalogContext[]|DatasetContext[]}"
       exclude="{string}"
       clear-all-button="{boolean}"
       hide-contexts-labels="{boolean}"
       [mycontext-label]="{string}">
</ods-filter-summary>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | DatasetContext<br>CatalogContext[]<br>DatasetContext[]<br>Catalog Context or Dataset Context to display the filters of. Can also be a list of contexts. |
| `exclude` | *string* | Optional: Name of parameters not to display, separated by commas. For example, q,rows,start<br>(default: none) |
| `clearAllButton` | *boolean* | Optional: display a "clear all" button underneath the active filters' list.<br>(default: true) |
| `hideContextsLabels` | *boolean* | Optional: if you are working with multiple contexts, the context's label will be displayed within the filter. Set this option to true if you'd like not to display those.<br>(default: false) |
| `[mycontextLabel]` | *string* | Optional: if you are working with multiple contexts, the context's name (that is "mycontext") will be displayed within the filter. Use this option to specify a custom label. |

### ods-clear-all-filters
Simple button to reset everything.

#### Usage
```html
<ods-clear-all-filters
       context="{CatalogContext|DatasetContext|CatalogContext[]|DatasetContext[]}"
       except="{String[]}">
</ods-clear-all-filters>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | DatasetContext<br>CatalogContext[]<br>DatasetContext[]<br>Catalog Context or Dataset Context to display the filters of, or a list of contexts |
| `except` | *String[]* | An array of parameters to exclude from the clearing operation |

### ods-searchbox
Text search bar.

#### Usage
```html
<ods-searchbox
       placeholder="{string}"
       sort="{string}"
       context="{CatalogContext}"
       [autofocus]="{string}"
       form-id="{string}">
</ods-searchbox>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `placeholder` | *string* | Controls the text to display as a placeholder when the search box is empty. |
| `sort` | *string* | Controls the default sort order for the results. |
| `context` | *CatalogContext* | Catalog Context indicating the domain to redirect the user to show the search results. If none, the search is performed on the local domain; that is, the domain to which the widget has been added.<br>(default: none) |
| `[autofocus]` | *string* | Adds the autofocus attribute to set the focus in the text search input. No value is required. |
| `formId` | *string* | Configures the id attribute of the form generated internally by the widget, which can be used from other HTML elements. For example, it can be used to submit the search from another button.<br>(default: none) |

### ods-text-search
Simple text search.

#### Usage
```html
<ods-text-search
       context="{CatalogContext|DatasetContext|CatalogContext[]|DatasetContext[]}"
       placeholder="{string}"
       field="{string}"
       suffix="{string}"
       autofocus="{string}"
       id="{string}">
</ods-text-search>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | DatasetContext<br>CatalogContext[]<br>DatasetContext[]<br>(mandatory) Catalog Context, Dataset Context, or array of context to use |
| `placeholder` | *string* | Text to display as a placeholder when the search box is empty<br>(default: none) |
| `field` | *string* | Name of a field the search will be restricted on (i.e., the widget will only allow to search on the textual content of the chosen field). If more than one context is declared, it is possible to specify different fields depending on these contexts, using the following syntax: mycontext-field. If a specific field is not set for a context, the value of the field parameter will be used by default. The search will be a simple text search that won't support query languages and operators.<br>(default: none) |
| `suffix` | *string* | Changes the default q query parameter into q.suffixValue. This parameter prevents widgets from overriding one another, for instance when multiple odsTextSearch widgets are used on the same page.<br>(default: none) |
| `autofocus` | *string* | Makes the search box automatically selected at loading of the page to start typing the search without selecting the search box manually beforehand. No value is required for this parameter to function. |
| `id` | *string* | Adds an id attribute to the search's text box, for example, to integrate the widget to a clickable label. |

#### Examples
```html
<ods-dataset-context context="events"
                     events-domain="https://documentation-resources.huwise.com/"
                     events-dataset="evenements-publics-openagenda-extract">
    <ods-text-search context="events" field="titre"></ods-text-search>
    <ods-table context="events"></ods-table>
</ods-dataset-context>

<ods-dataset-context context="events,trees"
                     events-domain="https://documentation-resources.huwise.com/"
                     events-dataset="evenements-publics-openagenda-extract"
                     trees-domain="https://documentation-resources.huwise.com/"
                     trees-dataset="les-arbres-remarquables-de-paris">
    <ods-text-search context="[events,trees]"
                     events-field="titre"
                     trees-field="libellefrancais"></ods-text-search>
    <ods-table context="events"></ods-table>
    <ods-table context="trees"></ods-table>
</ods-dataset-context>
```

### ods-select
Dropdown menu (Select box).

#### Usage
```html
<ods-select
       options="{array}"
       selected-values="{array}"
       label-modifier="{expression}"
       value-modifier="{expression}"
       on-change="{expression}"
       multiple
       is-loading="{boolean}"
       disabled
       placeholder="{string}">
</ods-select>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `options` | *array* | The input array of value which feeds the list of options |
| `selectedValues` | *array* | The variable name to use to store the selected options' values |
| `labelModifier` | *expression* | An expression to apply on the options' label<br>(default: none) |
| `valueModifier` | *expression* | An expression to apply on the options' value. This parameter is used to modify the form of the values exposed by selected-value.<br>(default: none) |
| `onChange` | *expression* | An expression to evaluate whenever an option has been (de)selected<br>(default: none) |
| `multiple` | *boolean* | When set to true, the menu will support multiple selections.<br>(default: false) |
| `isLoading` | *boolean* | Specifies whether the widget should initially display a loader. This parameter will be automatically set to false as soon as options are loaded.<br>(default: false) |
| `disabled` | *boolean* | Specifies whether the widget should be disabled.<br>(default: false) |
| `placeholder` | *string* | Specifies a short hint that describes the expected value of the select field.<br>(default: "Select one or more elements" or "Select one element") |

#### Examples
```html
<ods-dataset-context
    context="ctx"
    ctx-domain="https://documentation-resources.huwise.com/"
    ctx-dataset="les-arbres-remarquables-de-paris">
    <div ods-results="items" ods-results-context="ctx" ods-results-max="10">
        <ods-select
            disabled="items.length < 0"
            selected-values="selectedTrees"
            multiple="true"
            options="items"
            label-modifier="fields.libellefrancais"
            value-modifier="{ 'name': fields.libellefrancais, 'species': fields.espece }">
        </ods-select>
    </div>
</ods-dataset-context>

<ods-dataset-context
    context="ctx"
    ctx-domain="https://documentation-resources.huwise.com/"
    ctx-dataset="les-arbres-remarquables-de-paris"
    ctx-parameters="{ 'disjunctive.arrondissement': true, 'disjunctive.libellefrancais': true }">
    <div ods-facet-results="facetsArrondissement"
        ods-facet-results-context="ctx"
        ods-facet-results-facet-name="arrondissement">
        <ods-select
            options="facetsArrondissement"
            selected-values="ctx.parameters['refine.arrondissement']"
            label-modifier="name + ' (' + count + ')'"
            value-modifier="name"
            placeholder="Select one or more districts"
            multiple="true">
        </ods-select>
        <br/>
    </div>
    <div ods-facet-results="facetsLibelleFrancais"
        ods-facet-results-context="ctx"
        ods-facet-results-facet-name="libellefrancais">
        <ods-select
            options="facetsLibelleFrancais"
            selected-values="ctx.parameters['refine.libellefrancais']"
            label-modifier="name"
            value-modifier="name"
            placeholder="Select one or more trees"
            multiple="true">
        </ods-select>
        <br/>
    </div>
    <ods-table
        context="ctx"
        displayed-fields="libellefrancais, genre, arrondissement">
    </ods-table>
</ods-dataset-context>
```

### ods-timerange
Time range selector (From/To).

#### Usage
```html
<ods-timerange
       context="{DatasetContext|DatasetContext[]}"
       [time-field="{string}"]
       [{context}-time-field="{string}"]
       default-from="{string}"
       default-to="{string}"
       display-time="{string}"
       date-format="{string}"
       suffix="{string}"
       label-from="{string}"
       label-to="{string}"
       placeholder-from="{string}"
       placeholder-to="{string}"
       to="{string}"
       from="{string}">
</ods-timerange>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | DatasetContext[]<br>Dataset Context or array of context to use |
| `timeField` | *(optional)* | string<br>The value is the name of the field (date or datetime) to filter on.<br>Use this form if you apply the timerange to only one context.<br>(default: first date/datetime field available)<br>{context}TimeField<br>(optional)<br>string<br>The value is the name of the field (date or datetime) to filter on.<br>Use this form when you apply the timerange to multiple contexts. {context} must be replaced by the context name.<br>(default: first date/datetime field available) |
| `defaultFrom` | *string* | Default datetime for the "from" field: either "yesterday", "now" or a string representing a date. This value always uses the YYYY-MM-DD HH:mm or YYYY-MM-DD format.<br>(default: none) |
| `defaultTo` | *string* | Default datetime for the "to" field: either "yesterday", "now", or a string representing a date. This value always uses the YYYY-MM-DD HH:mm or YYYY-MM-DD format.<br>(default: none) |
| `displayTime` | *string* | Defines if the date selector displays the time selector as well<br>(default: true) |
| `dateFormat` | *string* | Defines the format for the date displayed in the inputs<br>(default: 'YYYY-MM-DD HH:mm') |
| `suffix` | *string* | (optional) Adds a suffix to the q.timerange, q.from_date or q.to_date parameter. This prevents widgets from overriding each other.<br>(default: 'fieldname') |
| `labelFrom` | *string* | Sets the label before the first input<br>(default: 'From') |
| `labelTo` | *string* | Sets the label before the second input<br>(default: 'to') |
| `placeholderFrom` | *string* | Sets the label before the first input<br>(default: '') |
| `placeholderTo` | *string* | Sets the label before the second input<br>(default: '') |
| `to` | *string* | Sets a variable that will get the iso formatted value of the first input<br>(default: none) |
| `from` | *string* | Sets a variable that will get the iso formatted value of the second input<br>(default: none) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="events"
                         events-domain="https://documentation-resources.huwise.com/"
                         events-dataset="evenements-publics-openagenda-extract">
        <ods-timerange context="events"
                       default-from="yesterday"
                       default-to="now"
                       display-time="true"></ods-timerange>
        <ods-table context="events"></ods-table>
    </ods-dataset-context>
    
    <ods-dataset-context context="events"
                         events-domain="https://documentation-resources.huwise.com/"
                         events-dataset="evenements-publics-openagenda-extract">
        <ods-timerange context="events"
                       date-format="DD/MM/YYYY"
                       default-from="2019-01-01"
                       default-to="2019-02-01"></ods-timerange>
        <ods-table context="events"></ods-table>
    </ods-dataset-context>
    
    <ods-dataset-context context="events"
                         events-domain="https://documentation-resources.huwise.com/"
                         events-dataset="evenements-publics-openagenda-extract">
        <div ods-datetime="datenow">
            <ods-timerange context="events"
                           date-format="DD/MM/YYYY"
                           default-from="{{ datenow|moment:'YYYY-MM-DD' }}"
                           default-to="{{ (datenow | momentadd:'months':3)|moment:'YYYY-MM-DD' }}"></ods-timerange>
        </div>
        <ods-table context="events"></ods-table>
    </ods-dataset-context>
  </body>
</html>
```

### ods-date-range-slider
Slider for a date range.

#### Usage
```html
<ods-date-range-slider
       context="{DatasetContext|DatasetContext[]}"
       initial-from="{string}"
       initial-to="{string}"
       start-bound="{expression}"
       end-bound="{expression}"
       date-format="{string}"
       date-field="{string}"
       precision="{string}"
       suffix="{string}"
       to="{string}"
       from="{string}">
</ods-date-range-slider>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | DatasetContext[]<br>Dataset Context or array of context to use |
| `initialFrom` | *string* | Default date for the "from" field: "yesterday", "now", or a string representing a date<br>(default: none) |
| `initialTo` | *string* | Default date for the "to" field: "yesterday", "now", or a string representing a date<br>(default: none) |
| `startBound` | *expression* | Beginning bound of the range slider, it will define the minimum selectable from "yesterday", "now", or a string representing a date. As an AngularJS expression is expected, no need to use syntax for variables or expressions, and if you want to provide a static string value, surround it with simple quotes.<br>(default: none) |
| `endBound` | *expression* | End bound of the range slider, it will define the maximum selectable to "yesterday", "now", or a string representing a date. As an AngularJS expression is expected, no need to use syntax for variables or expressions, and if you want to provide a static string value, surround it with simple quotes.<br>(default: none) |
| `dateFormat` | *string* | Defines the format to render the two bounds and the selection.<br>(default: 'YYYY-MM-DD') |
| `dateField` | *string* | Date field to query on. If no field is provided, the first date type field of the dataset is used.<br>(default: none) |
| `precision` | *string* | Defines the precision, 'day', 'month' or 'year', default is 'day'<br>(default: 'day') |
| `suffix` | *string* | Context parameter query suffix. Used to avoid collision with other widget queries.<br>(default: none) |
| `to` | *string* | Sets a variable that will get the iso formatted value of the first input<br>(default: none) |
| `from` | *string* | Sets a variable that will get the iso formatted value of the second input<br>(default: none) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="ctx"
        ctx-dataset="product-release-notes"
        ctx-domain="documentation-resources">
        <div class="ods-box" ng-init="obj = {}">
            <ods-date-range-slider context="ctx"
                date-format="YYYY"
                precision="year"
                initial-from="2019/01/01"
                initial-to="2019/12/31"
                start-bound="'2010/01/01'"
                end-bound="'2020/03/30'"
                from="obj.from"
                to="obj.to">
            </ods-date-range-slider>
            <br/>
            <p>
                {{ obj.from }} -- {{ obj.to }}
            </p>
        </div>
        <ods-table context="ctx"></ods-table>
    </ods-dataset-context>
  </body>
</html>
```

### ods-timescale
Time scale selector (Year/Month/Day).

#### Usage
```html
<ods-timescale
       context="{DatasetContext|DatasetContext[]}"
       [time-field="{string}"]
       [*-time-field="{string}"]
       [default-value="{string}"]>
</ods-timescale>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | DatasetContext[]<br>Dataset Context or array of context to use |
| `timeField` | *(optional)* | string<br>Name of the field (date or datetime) to filter on<br>(default: first date/datetime field available)<br>*TimeField<br>(optional)<br>string<br>For each context, you can set the name of the field (date or datetime) to filter on.<br>(default: first date/datetime field available) |
| `defaultValue` | *(optional)* | string<br>Sets the default timescale.<br>(default: everything) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="events"
                         events-domain="https://documentation-resources.huwise.com/"
                         events-dataset="evenements-publics-openagenda-extract">
        <ods-timescale context="events" default-value="everything"></ods-timescale>
        <ods-map context="events"></ods-map>
    </ods-dataset-context>
  </body>
</html>
```

### ods-tag-cloud
Word cloud (often acts as a filter on click).

#### Usage
```html
<ods-tag-cloud
       context="{CatalogContext|DatasetContext}"
       facet-name="{string}"
       max="{number}"
       redirect-to="{string}"
       context-to-refine="{CatalogContext|DatasetContext}">
</ods-tag-cloud>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | DatasetContext<br>Catalog Context or Dataset Context to use |
| `facetName` | *string* | Name of the facet to build the tag cloud from |
| `max` | *number* | Maximum number of tags to show in the cloud<br>(default: all) |
| `redirectTo` | *string* | URL. If specified, a click on any tag will redirect to the given URL and apply the filter there.<br>(default: none) |
| `contextToRefine` | *CatalogContext* | DatasetContext<br>Specifies the context that will be refined. If not specified at all, the refined context will be the one defined through the context parameter.<br>(default: current context) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="catalog" catalog-domain="data.huwise.com">
        <ods-tag-cloud context="catalog" facet-name="keyword"></ods-tag-cloud>
    </ods-catalog-context>
  </body>
</html>
```

### ods-toggle-model
On/off button for a variable.

#### Usage
```html
<ANY ods-toggle-model="{Object}"
     ods-toggle-key="{string}"
     ods-toggle-value="{string}"
     ods-store-as="{string}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsToggleModel` | *Object* | Object to apply the toggle on |
| `odsToggleKey` | *string* | The key holding the toggled value |
| `odsToggleValue` | *string* | The toggled value |
| `odsStoreAs` | *string* | The type of the resulting variable. The authorized values are 'array' and 'csv'.<br>(default: array) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-catalog-context context="catalog"
                         catalog-domain="https://hub.huwise.com"
                         catalog-parameters="{'disjunctive.publisher':true}">
        <label><input type="checkbox" ods-toggle-model="catalog.parameters" ods-toggle-key="refine.publisher" ods-toggle-value="OpenStreetMap"> OpenStreetMap</label>
        <label><input type="checkbox" ods-toggle-model="catalog.parameters" ods-toggle-key="refine.publisher" ods-toggle-value="Eurostat"> Eurostat</label>
        <div ods-results="items" ods-results-context="catalog" ods-results-max="10">
            {{items.length}}
        <table>
            <tr>
                <td>Publisher</td>
                <td>Dataset</td>
            </tr>
            <tr ng-repeat="item in items">
                <td>{{item.metas.publisher}}</td>
                <td>{{item.datasetid}}</td>
            </tr>
        </table>
        </div>
    </ods-catalog-context>
  </body>
</html>
```

### refineOnClick
(Directive Attribute) Makes an element clickable to filter.

#### Usage
```html
<ANY refine-on-click>
   ...
</ANY>
```

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <my-directive refine-on-click
                  refine-on-click-context="mycontext,mycontext2"
                  refine-on-click-mycontext-replace-refine="true"
                  refine-on-click-mycontext-record-field="field1"
                  refine-on-click-mycontext-context-field="field2"
                  refine-on-click-mycontext2-record-field="field3"
                  refine-on-click-mycontext2-context-field="field4"></my-directive>
  </body>
</html>
```

## 6. Logic & KPIs (Logic Only)

> **Role:** Invisible calculations or key figure display (KPI).
### ods-analysis
Calculates an aggregation (avg, sum) without displaying it (for use in a variable).

#### Usage
```html
<ANY ods-analysis="{string}"
     ods-analysis-context="{DatasetContext}"
     ods-analysis-max="{number}"
     ods-analysis-x="{string}"
     ods-analysis-sort="{string}"
     ods-analysis-serie-name="{string}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsAnalysis` | *string* | (mandatory) Name of the variable<br>(default: analysis) |
| `odsAnalysisContext` | *DatasetContext* | (mandatory) Dataset Context to use. |
| `odsAnalysisMax` | *number* | Maximum number of results to show.<br>(default: all) |
| `odsAnalysisX` | *string* | Name of the field used as X-axis (e.g., date or datetime field, facet, etc.)<br>(default: none) |
| `odsAnalysisSort` | *string* | Name of the series to sort on.<br>Note that - before the name of the series indicates that the sorting will be descending instead of ascending (e.g., -serieName).<br>(default: none) |
| `odsAnalysisSerieName` | *string* | Function to apply:<br>AVG: average<br>COUNT<br>MIN: minimum<br>MAX: maximum<br>STDDEV: standard deviation<br>SUM<br>Must be written in the following form: FUNCTION(fieldname).<br>(default: none) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="tree"
                         tree-dataset="les-arbres-remarquables-de-paris"
                         tree-domain="https://documentation-resources.huwise.com/">
        <table class="table table-bordered table-condensed table-striped">
            <thead>
                <tr>
                    <th>Tree name</th>
                    <th>Height</th>
                    <th>Girth</th>
                </tr>
            </thead>
            <tbody>
                <tr ods-analysis="analysis"
                    ods-analysis-context="tree"
                    ods-analysis-max="10"
                    ods-analysis-x="espece"
                    ods-analysis-sort="girth"
                    ods-analysis-serie-height="AVG(hauteur_en_m)"
                    ods-analysis-serie-height-cumulative="false"
                    ods-analysis-serie-girth="AVG(circonference_en_cm)"
    
                    ng-repeat="result in analysis.results">
    
                    <td>{{ result.x }}</td>
                    <td>{{ result.height|number:2 }}</td>
                    <td>{{ result.girth|number:2 }}</td>
                </tr>
            </tbody>
        </table>
    </ods-dataset-context>
  </body>
</html>
```

### ods-aggregation
Directly displays the result of an aggregation.

#### Usage
```html
<ANY ods-aggregation="{string}"
     ods-aggregation-context="{DatasetContext}"
     ods-aggregation[-variablename]-context="{DatasetContext}"
     ods-aggregation-function="{string}"
     ods-aggregation[-variablename]-function="{string}"
     ods-aggregation-expression="{string}"
     ods-aggregation[-variablename]-expression="{string}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsAggregation` | *string* | (mandatory) Name of the variable that holds the result of the aggregation. For multiple aggregations, variable names must be separated with commas.<br>(default: aggregation) |
| `odsAggregationContext` | *DatasetContext* | (mandatory) Dataset Context to use. |
| `odsAggregation[Variablename]Context` | *DatasetContext* | Context specific to the [Variablename] aggregation. [Variablename] must be replaced with the name of the variable, declared through the odsAggregation parameter. |
| `odsAggregationFunction` | *string* | (mandatory) Aggregation function to apply:<br>AVG: average<br>COUNT<br>MIN: minimum<br>MAX: maximum<br>STDDEV: standard deviation<br>SUM<br>(default: COUNT) |
| `odsAggregation[Variablename]Function` | *string* | Function specific to the [Variablename] aggregation. [Variablename] must be replaced with the name of the variable, declared through the odsAggregation parameter.<br>(default: COUNT) |
| `odsAggregationExpression` | *string* | (optional only with the COUNT function) Expression to apply the function on (e.g., the name of a field).<br>(default: none) |
| `odsAggregation[Variablename]Expression` | *string* | Expression specific to the [Variablename] aggregation. [Variablename] must be replaced with the name of the variable, declared through the odsAggregation parameter.<br>(default: none) |

#### Examples
```html
<ods-dataset-context context="tree"
                 tree-dataset="les-arbres-remarquables-de-paris"
                 tree-domain="https://documentation-resources.huwise.com/">
<div ods-aggregation="height"
     ods-aggregation-context="tree"
     ods-aggregation-expression="hauteur_en_m"
     ods-aggregation-function="AVG">
    Average height is {{ height | number }} meters.
</div>
</ods-dataset-context>

<ods-dataset-context context="commute,demographics"
                 commute-dataset="average-commute-time-by-county"
                 commute-domain="https://documentation-resources.huwise.com/"
                 demographics-dataset="us-cities-demographics"
                 demographics-domain="https://documentation-resources.huwise.com/">
<div ods-aggregation="people, time"
     ods-aggregation-people-context="demographics"
     ods-aggregation-people-function="SUM"
     ods-aggregation-people-expression="count"
     ods-aggregation-time-context="commute"
     ods-aggregation-time-function="AVG"
     ods-aggregation-time-expression="commuting_time">
    For {{ people }} people in the US, the average commute time in 2015 was {{ time|number:0 }} minutes.
</div>
</ods-dataset-context>
<ods-dataset-context context="tree"
                 tree-dataset="les-arbres-remarquables-de-paris"
                 tree-domain="https://documentation-resources.huwise.com/">
<div ods-aggregation="total, mingirth, maxgirth"
     ods-aggregation-context="tree"
     ods-aggregation-total-function="COUNT"
     ods-aggregation-maxgirth-expression="circonference_en_cm"
     ods-aggregation-maxgirth-function="MAX"
     ods-aggregation-mingirth-expression="circonference_en_cm"
     ods-aggregation-mingirth-function="MIN">
    There are {{ total }} remarkable trees in Paris, with girth ranging from {{ mingirth }} to {{ maxgirth }} cm.
</div>
</ods-dataset-context>
```

### ods-subaggregation
Sub-aggregation for nested calculations.

#### Usage
```html
<ANY ods-subaggregation="{string}"
     ods-subaggregation-serie*="{number}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `odsSubaggregation` | *string* | Analysis results |
| `odsSubaggregationSerie*` | *number* | Aggregation expression |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="tree" tree-dataset="les-arbres-remarquables-de-paris" tree-domain="https://documentation-resources.huwise.com/">
        <div
            ods-analysis="analysis"
            ods-analysis-context="tree"
            ods-analysis-max="10"
            ods-analysis-x-genre="genre"
            ods-analysis-x-espace="espece"
            ods-analysis-sort="circonference"
            ods-analysis-serie-height="AVG(hauteur_en_m)"
            ods-analysis-serie-height-cumulative="false"
            ods-analysis-serie-girth="AVG(circonference_en_cm)">
            <div
                ods-subaggregation="analysis.results"
                ods-subaggregation-serie-maxheight="MAX(height)"
                ods-subaggregation-serie-avggirth="MEAN(girth)">
                max height: {{ results[0].maxheight|number:2 }}<br>
                average girth: {{ results[0].avggirth|number:2 }}
            </div>
        </div>
    </ods-dataset-context>
  </body>
</html>
```

### ods-dataset-schema
Exposes the field structure of a dataset.

#### Usage
```html
<ods-dataset-schema
       context="{DatasetContext}">
</ods-dataset-schema>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *DatasetContext* | Dataset Context |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="tree"
                         tree-dataset="les-arbres-remarquables-de-paris"
                         tree-domain="https://documentation-resources.huwise.com/">
        <ods-dataset-schema context="tree"></ods-dataset-schema>
    </ods-dataset-context>
  </body>
</html>
```

## 7. Layout & Utilities

> **Role:** HTML structure, UI, and external integrations.
* **Structure:**
    * `ods-simple-tabs` / `ods-simple-tab`: Tabs.
#### Usage
```html
<ods-simple-tabs
       sync-to-scope="{string}">
</ods-simple-tabs>
<ods-simple-tab
       label="{string}"
       fontawesome-class="{string}"
       keep-content="{boolean}">
</ods-simple-tab>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `syncToScope` | *string* | Name of parent scope variable to sync the current active tab<br>(default: 'simpleTabActive')<br>Param	Type	Details<br>label<br>string<br>The label to be displayed in the tab |
| `fontawesomeClass` | *string* | The Font Awesome icon name used for the tab, without the 'fa-' prefix |
| `keepContent` | *boolean* | By default, the widget destroys and rebuilds the pane content at deselection/selection. It acts like an ng-if when the panel is selected/deselected.<br>When set to true, the widget does not destroy and rebuild the pane content at deselection/selection.<br>(default: false) |

#### Examples
```html
* `ods-pagination-block`: Manual pagination.
```

#### Usage
```html
<ods-pagination-block
       context="{CatalogContext|DatasetContext}"
       per-page="{number}"
       nofollow="{boolean}"
       [container-identifier]="{string}">
</ods-pagination-block>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `context` | *CatalogContext* | DatasetContext<br>Catalog Context or Dataset Context to use |
| `perPage` | *number* | Controls the number of results per page.<br>(default: 10) |
| `nofollow` | *boolean* | When set to true, all links within the widget (used to change page) will contain a rel="nofollow" attribute. It should be used if you don't want search engines to crawl all the pages of your widget.<br>(default: false) |
| `[containerIdentifier]` | *string* | By default, changing the page will trigger a scroll to the top of the window. You can use this parameter to specify the ID of the element that will contain the results (e.g., "my-results") so that the behavior is more precise:<br>If your results are inside a container that is used to vertically scroll the results, the container's scroll will be set at the start.<br>If your results are inside a container that doesn't have a scrollbar, the page itself will scroll to the start of the container. Note: In the second situation, some CSS properties may prevent the widget from understanding that it doesn't have a scrollbar. As a result, the widget won't be able to scroll scrolling to the top of the container. This issue may be caused by the odsPaginationBlock widget slightly overflowing its container, typically because of large fonts or higher line-height settings. In this situation, forcing a height on the widget may fix the issue. |

#### Examples
```html
* `ods-pop-in`: Modal window (Popup).
```

#### Usage
```html
<ods-pop-in
       name="{string}"
       title="{string}"
       display-after="{number}"
       display-only-once="{boolean}">
</ods-pop-in>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `name` | *string* | The name of the pop-in, used internally to uniquely reference it (required) |
| `title` | *string* | The title displayed inside the pop-up windows<br>(default: '') |
| `displayAfter` | *number* | The delay in second before displaying the pop-up window<br>(default: 10) |
| `displayOnlyOnce` | *boolean* | When set to false, the pop-up window will be displayed at each browsing session of the user.<br>(default: true) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-pop-in display-after="5" name="test" display-only-once="false">
        <div style="text-align: center;">
            <i class="fa fa-thumbs-o-up" style="color: #FFD202; font-size: 40px"></i>
        </div>
        <div style="text-align: center;">
            <h4 id="example_-signup-to-improve-your-data-experience-">
                Signup to improve your data experience
            </h4>
        </div>
        <p>
           Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
        </p>
        <div style="text-align: center;">
            <a href="" ng-click="hidePopIn()">Signup now to improve your experience <i class="fa fa-arrow-right"></i></a>
        </div>
    </ods-pop-in>
  </body>
</html>


  * `ods-auto-resize`: Automatic height adjustment.
```

#### Usage
```html
<ANY ods-auto-resize>
   ...
</ANY>
```

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <div ods-auto-resize>I fill the height</div>
  </body>
</html>

* **UI Elements:**
    * `ods-spinner`: Loading indicator.
```

#### Usage
```html
<ods-spinner>
</ods-spinner>
```

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-spinner></ods-spinner> Loading
  </body>
</html>

  * `ods-widget-tooltip`: Generic tooltip.
```

#### Usage
```html
<ANY ods-widget-tooltip>
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="affiches"
                         affiches-domain="https://documentation-resources.huwise.com/"
                         affiches-dataset="affiches-anciennes">
        <ods-media-gallery context="affiches" ods-auto-resize ods-widget-tooltip>
            <h5 id="example_source_my-custom-tooltip">My custom tooltip</h5>
            {{ getRecordTitle(record) }}
        </ods-media-gallery>
    </ods-dataset-context>
  </body>
</html>

  * `ods-picto` / `ods-theme-picto`: ODS Icons/Pictograms.
```

#### Usage
```html
<ods-picto
       url="{string}"
       local-id="{string}"
       color="{string}"
       color-by-attribute="{Object}"
       classes="{string}">
</ods-picto>

<ods-theme-picto
       theme="{string}">
</ods-theme-picto>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `url` | *string* | The URL of the SVG or image to display |
| `localId` | *string* | The ID of the SVG to use in the current page |
| `color` | *string* | The color to use to fill the SVG |
| `colorByAttribute` | *Object* | An object containing a mapping between elements within the SVG, and colors. The elements within the SVG with a matching data-fill-id attribute take the corresponding color. |
| `classes` | *string* | The classes to directly apply to the SVG element<br>Param	Type	Details<br>theme<br>string<br>The label of the theme to display the pictogram of |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-picto url="'assets/huwise-logo-hc.svg'"
               color="'#33629C'" style="width: 64px; height: 64px"></ods-picto>
  </body>
</html>

  * `ods-datetime`: Date formatter.
```

#### Usage
```html
<ANY ods-datetime>
   ...
</ANY>
```

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ANY ods-datetime="datetime">
        {{ datetime|moment:'YYYY-MM-DD HH:mm:ss' }}
    </ANY>
  </body>
</html>

* **System:**
    * `ods-page-refresh`: Automatic page refresh.
```

#### Usage
```html
<ods-page-refresh
       delay="{Number}">
</ods-page-refresh>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `delay` | *Number* | The number of milliseconds to wait before refreshing the page. The minimum value is 10000.<br>(default: 10000) |

#### Examples
```html
* `ods-timer`: Generic timer.
```

#### Usage
```html
<ods-timer
       delay="{Number}"
       stop-condition="{Expression}"
       auto-start="{Boolean}"
       [exec]="{Expression}">
</ods-timer>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `delay` | *Number* | The number of milliseconds to wait before executing the expression. The minimum value is 100.<br>(default: 1000) |
| `stopCondition` | *Expression* | An AngularJS expression returning 'true' or 'false'. The timer stops when the condition is 'false'.<br>(default: false) |
| `autoStart` | *Boolean* | Starts the timer automatically when the page loads.<br>(default: false) |
| `[exec]` | *Expression* | An AngularJS expression to execute. |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-dataset-context context="events"
                         events-domain="https://documentation-resources.huwise.com/"
                         events-dataset="evenements-publics-openagenda-extract">
        <div ng-init="values = {'from':undefined,'to':undefined}">
            <ods-timerange context="events"
                    default-from="2019/01/01"
                    default-to="2019/02/31"
                    from="values.from"
                    to="values.to">
            </ods-timerange>
            <ods-timer stop-condition="false"
                       delay="3000"
                       exec="values.from = (values.from | momentadd : 'day' : 1 | moment : 'YYYY-MM-DD');
                             values.to = (values.to | momentadd : 'day' : 1 | moment : 'YYYY-MM-DD');">
            </ods-timer>
            <div>
                <h1 ods-aggregation="cnt"
                    ods-aggregation-context="events"
                    ods-aggregation-function="COUNT">
                    # events : {{ cnt  | number}}
                </h1>
                <ods-table context="events"></ods-table>
            </div>
        </div>
    </ods-dataset-context>
  </body>
</html>

  * `ods-get-element-layout` / `ods-get-window-layout`: Sizing helpers.
```

#### Usage
```html
<ANY ods-get-element-layout>
   ...
</ANY>

<ANY ods-get-window-layout>
   ...
</ANY>
```

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <div ods-get-element-layout="layout">
        {{ layout.height }} px
    </div>
  </body>
</html>

<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <div ods-get-window-Layout="mylayout">
        {{ mylayout.width }} px
    </div>
  </body>
</html>

* **External Integrations:**
    * `ods-social-buttons`: Social media sharing.
```

#### Usage
```html
<ANY ods-social-buttons
     buttons="{string}"
     title="{string}"
     url="{string}">
   ...
</ANY>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `buttons` | *string* | A comma-separated list of buttons you want to display<br>(default: 'twitter,facebook,linkedin,email') |
| `title` | *string* | Title of the post on social media<br>(default: current page's title) |
| `url` | *string* | URL attached to the post on social media<br>(default: current page's url) |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-social-buttons buttons="twitter,linkedin"></ods-social-buttons>
  </body>
</html>

  * `ods-disqus`: Comments.
```

#### Usage
```html
<ods-disqus
       shortname="{string}"
       identifier="{string}">
</ods-disqus>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `shortname` | *string* | Disqus short name for your account. If not specified, ODSWidgetsConfig.disqusShortname will be used. |
| `identifier` | *string* | By default, the discussion is tied to the URL of the page. If you want to be independent from the URL or share the discussion between two or more pages, you can define an identifier in this parameter. Disqus recommends always doing this from the start.<br>(default: none) |

#### Examples
```html
* `ods-gist`: GitHub Gist embed.
```

#### Usage
```html
<ods-gist
       username="{string}"
       gist-id="{string}">
</ods-gist>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `username` | *string* | The GitHub username |
| `gist-id` | *string* | The Gist identifier. See the Gist URL to find it. |

#### Examples
```html
<!doctype html>
<html ng-app="ods-widgets">
  <head>
    <script src="https://code.jquery.com/jquery-3.7.0.min.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-animate.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.3/angular-sanitize.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/ods-widgets.js"></script>
    <script src="https://help.opendatasoft.com/widgets/grunt-scripts/docs-load-css.js"></script>
  </head>
  <body>
    <ods-gist username="Amli" gist-id="b845c8d4b3a2ce08c0a5ce3dd0d7625d"></ods-gist>
  </body>
</html>

  * `ods-hubspot-form`: HubSpot form.
```

#### Usage
```html
<ods-hubspot-form
       portal-id="{string}"
       form-id="{string}">
</ods-hubspot-form>
```

#### Parameters
| Param | Type | Details |
| :--- | :--- | :--- |
| `portalId` | *string* | The portal ID |
| `formId` | *string* | The form ID |

#### Examples
```html
<ods-hubspot-form portal-id="1234567" form-id="d1234564-987987987-4564654-7897-456465465"></ods-hubspot-form>
```


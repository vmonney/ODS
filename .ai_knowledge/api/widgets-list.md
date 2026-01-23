# ODS Widgets API Reference

## 1. Contexts (Data Fetching)

### ods-dataset-context
**Purpose:** Fundamental wrapper to fetch dataset data.
**Syntax:**
```html
<ods-dataset-context context="ctxName"
                     ctxName-dataset="datasetId"
                     ctxName-domain="domainUrl"
                     ctxName-parameters="{'refine.field':'value', 'sort':'field'}">
    <!-- content -->
</ods-dataset-context>
```
**Key Attributes:**
*   `context`: Variable name(s) for the context (comma-separated).
*   `{name}-dataset`: Dataset ID.
*   `{name}-domain`: (Optional) Source domain.
*   `{name}-parameters`: (Optional) Object for filters/queries.

### ods-catalog-context
**Purpose:** Access the list of all datasets (catalog) metadata.
**Syntax:**
```html
<ods-catalog-context context="catalogCtx">
    <!-- content -->
</ods-catalog-context>
```

### ods-domain-statistics
**Purpose:** Global portal stats (dataset count, etc.).
**Syntax:** `<ods-domain-statistics context="ctx"></ods-domain-statistics>`

## 2. Visualization (Charts)

### ods-chart
**Purpose:** Chart container.
**Syntax:**
```html
<ods-chart single-y-axis="true" align-month="true">
    <ods-chart-query context="ctx" field-x="dateField" timescale="month">
        <ods-chart-serie expression-y="valueField" chart-type="column" function-y="SUM" color="#HEX"></ods-chart-serie>
    </ods-chart-query>
</ods-chart>
```
**ods-chart Attributes:** `single-y-axis`, `min`, `max`, `step`, `logarithmic`, `display-legend`, `label-x`.
**ods-chart-query Attributes:** `context`, `field-x` (group by), `timescale` (year/month/day), `maxpoints`, `sort`, `stacked` (normal/percent).
**ods-chart-serie Attributes:** `expression-y` (value field), `function-y` (COUNT, AVG, SUM, MIN, MAX), `chart-type` (line, spline, area, areaspline, column, bar, pie, treemap, spiderweb), `color`, `label-y`, `scientific-display`.

### ods-adv-analysis
**Purpose:** Advanced aggregations (Vega-lite style logic) without visual chart (data only).
**Syntax:**
```html
<div ods-adv-analysis="results"
     ods-adv-analysis-context="ctx"
     ods-adv-analysis-select="sum(field) as mySum"
     ods-adv-analysis-group-by="category">
     {{ results }}
</div>
```

### ods-gauge
**Purpose:** KPI Gauge.
**Syntax:** `<ods-gauge value="50" max="100" display-mode="circle"></ods-gauge>`

## 3. Maps

### ods-map
**Purpose:** Interactive map container.
**Syntax:**
```html
<ods-map context="ctx" location="zoom,lat,lon">
    <ods-map-layer context="ctx" color="#HEX" display="auto"></ods-map-layer>
</ods-map>
```
**ods-map Attributes:** `location` (e.g. `12,48.8,2.3`), `scroll-wheel-zoom` (true/false), `basemap`, `static-map`.

### ods-map-layer
**Purpose:** Data layer on the map.
**Attributes:**
*   `context`: Linked context.
*   `color`: Hex code.
*   `picto`: ODS picto name.
*   `display`: `auto`, `markers`, `heatmap`, `choropleth`, `categories`.
*   `show-marker`: (boolean) Show pin shape.
*   `function`, `expression`: For heatmaps/choropleths (e.g., `AVG`, `price`).
*   `color-categories`: Object mapping values to colors.
*   `color-numeric-ranges`: Object mapping thresholds to colors.

### ods-geotooltip
**Purpose:** Custom tooltip content for map markers.
**Syntax:** `<ods-geotooltip record="record"> content... </ods-geotooltip>`

### ods-legend
**Purpose:** Standalone legend for maps/charts.
**Syntax:** `<ods-legend color-gradient="gradientObj" title="My Legend"></ods-legend>`

## 4. Lists & Iterators

### ods-result-enumerator
**Purpose:** Iterate over context records (pagination included).
**Syntax:**
```html
<ods-result-enumerator context="ctx">
    <div>{{ item.fields.title }}</div>
</ods-result-enumerator>
```

### ods-results
**Purpose:** Raw iterator (like ng-repeat) without UI.
**Syntax:** `<div ods-results="items" ods-results-context="ctx">{{ items.length }}</div>`

### ods-table
**Purpose:** Standard data table.
**Syntax:** `<ods-table context="ctx" displayed-fields="field1,field2"></ods-table>`

### ods-infinite-scroll-results
**Purpose:** Infinite scrolling list.
**Syntax:**
```html
<ods-infinite-scroll-results context="ctx">
    <div>{{ item.fields.title }}</div>
</ods-infinite-scroll-results>
```

## 5. Filters & Inputs

### ods-facets
**Purpose:** Sidebar filters (faceted search).
**Syntax:**
```html
<ods-facets context="ctx">
    <ods-facet name="category_field"></ods-facet>
</ods-facets>
```

### ods-text-search
**Purpose:** Text search input.
**Syntax:** `<ods-text-search context="ctx" placeholder="Search..."></ods-text-search>`

### ods-timerange
**Purpose:** Date range slider/picker.
**Syntax:** `<ods-timerange context="ctx" default-from="year" default-to="year"></ods-timerange>`

### ods-select (Preferred over HTML select)
**Purpose:** Dropdown filter.
**Syntax:**
```html
<ods-select selected-values="ctx.parameters['refine.field']"
            options="items"
            label-modifier="name"
            value-modifier="name">
</ods-select>
```

### ods-filter-summary
**Purpose:** specific component to display selected filters.
**Syntax:** `<ods-filter-summary context="ctx"></ods-filter-summary>`

## 6. Media

### ods-media-gallery
**Purpose:** Grid of images from dataset.
**Syntax:** `<ods-media-gallery context="ctx" image-field="photo"></ods-media-gallery>`

### ods-slideshow
**Purpose:** Image carousel.
**Syntax:** `<ods-slideshow context="ctx" image-field="photo"></ods-slideshow>`
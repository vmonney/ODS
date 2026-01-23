# ODS Layout Patterns

## Dashboard Structures

### 1. Dashboard with Filters Header
**Structure:**
1.  **Header Section:** Title + `ods-facets` (or `ods-select`) for filtering.
2.  **KPI Section:** Row of `kpi-card`s driven by `ods-aggregation` or `ods-adv-analysis`.
3.  **Visualization Section:** Grid of `ods-chart` and `ods-map`.

**Code Skeleton:**
```html
<ods-dataset-context context="ctx" ctx-dataset="id">
    <!-- Header -->
    <section class="header">
        <div class="container">
            <h1>Dashboard Title</h1>
            <!-- Filters -->
            <div class="filters">
                <ods-facet-results context="ctx" facet-name="field" ods-results="items">
                    <ods-select options="items" selected-values="ctx.parameters['refine.field']"></ods-select>
                </ods-facet-results>
            </div>
        </div>
    </section>

    <!-- KPIs -->
    <section class="kpis">
        <div class="container">
            <div class="row">
                <div class="col-md-4">
                    <div class="kpi-card" ods-aggregation="val" ods-aggregation-context="ctx" ods-aggregation-function="COUNT">
                        {{ val }}
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Visualizations -->
    <section class="viz">
        <div class="container">
            <div class="row">
                <div class="col-md-8"><ods-chart context="ctx">...</ods-chart></div>
                <div class="col-md-4"><ods-map context="ctx">...</ods-map></div>
            </div>
        </div>
    </section>
</ods-dataset-context>
```

### 2. Multi-Context Dashboard
**Use Case:** Comparing two datasets or pre-filtered views (e.g., 2015 vs 2016).
**Pattern:** Define multiple contexts in the root `ods-dataset-context`.
**Code Skeleton:**
```html
<ods-dataset-context context="ctx1,ctx2"
                     ctx1-dataset="dataset" ctx1-parameters="{'refine.year':'2015'}"
                     ctx2-dataset="dataset" ctx2-parameters="{'refine.year':'2016'}">
    <div class="row">
        <div class="col-md-6">
            <h2>2015</h2>
            <ods-chart context="ctx1">...</ods-chart>
        </div>
        <div class="col-md-6">
            <h2>2016</h2>
            <ods-chart context="ctx2">...</ods-chart>
        </div>
    </div>
</ods-dataset-context>
```

### 3. Dashboard with Tabs
**Use Case:** Organizing content to avoid scrolling.
**Component:** `ods-simple-tabs`
**Code Skeleton:**
```html
<div class="container">
    <ods-simple-tabs>
        <ods-simple-tab label="Overview">
            <!-- Tab 1 Content -->
        </ods-simple-tab>
        <ods-simple-tab label="Detailed Analysis">
            <!-- Tab 2 Content -->
        </ods-simple-tab>
    </ods-simple-tabs>
</div>
```

### 4. Sticky Filter Bar
**Use Case:** Keeping filters accessible while scrolling.
**CSS Class:** `.row-sticky`
**Code Skeleton:**
```html
<nav class="row row-sticky">
    <div class="menu z-depth-2">
        <ods-text-search context="ctx"></ods-text-search>
        <ods-timerange context="ctx"></ods-timerange>
    </div>
</nav>
```

## Grid System
ODS uses a standard **Bootstrap 3** grid system.
*   `container` or `container-fluid` wrapper.
*   `row` wrapper for columns.
*   `col-md-X`, `col-sm-X`, `col-xs-X` (Total 12).
*   `col-md-offset-X`.
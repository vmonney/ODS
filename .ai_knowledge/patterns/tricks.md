# ODS Implementation Tricks & Recipes

## 1. Advanced Visualizations

### Age Pyramid
**Logic:** Uses `ods-adv-analysis` to fetch data grouped by Gender and Age, then renders custom HTML bars.
**Requirements:** `ods-adv-analysis`, CSS for bars.
**Code Pattern:**
1.  Fetch data grouped by `gender, age`.
2.  Calculate max value for scale.
3.  Loop through ages (`ng-repeat`), render two bars (left/right) per age.
4.  Width = `(value / max) * 100%`.

### Heatmap Grid (CSS Grid)
**Logic:** Uses `ods-adv-analysis` to group by X and Y fields, then maps results to CSS Grid coordinates.
**Requirements:** `display: grid`.
**Code Pattern:**
```html
<div class="heatmap" style="display: grid;">
    <!-- Loop results -->
    <div class="cell" 
         ng-repeat="item in results" 
         style="grid-column: {{ xIndex }}; grid-row: {{ yIndex }}; background-color: {{ getColor(item.value) }}">
         {{ item.value }}
    </div>
</div>
```

## 2. Interaction Tricks

### Drill-Down Charts (Refine on Click)
**Logic:** Clicking a chart bar refines the context, revealing a secondary chart.
**Mechanism:** `ng-if` based on `ctx.parameters['refine.field']`.
**Code Pattern:**
```html
<!-- Level 1 -->
<div ng-if="!ctx.parameters['refine.country']">
    <ods-chart>
        <ods-chart-serie ... refine-on-click-context="ctx" refine-on-click-ctx-context-field="country"></ods-chart-serie>
    </ods-chart>
</div>

<!-- Level 2 (Shown when refined) -->
<div ng-if="ctx.parameters['refine.country']">
    <button ng-click="ctx.parameters['refine.country'] = undefined">Back</button>
    <ods-chart>
        <!-- Detailed chart -->
    </ods-chart>
</div>
```

### Custom Date Range Initialization
**Logic:** Fetch min/max dates from dataset using `ods-adv-analysis` to initialize `ods-date-range-slider` bounds correctly.
**Code Pattern:**
```html
<div ods-adv-analysis="dates" context="ctx" select="min(date) as min, max(date) as max">
    {{ bounds.min = dates[0].min; bounds.max = dates[0].max; "" }}
</div>
<ods-date-range-slider ng-if="bounds.min" initial-from="{{ bounds.min }}" ...></ods-date-range-slider>
```

## 3. Data Processing

### Top 10 List (Custom HTML)
**Logic:** Use `ods-analysis` to fetch sorted results, then `ng-repeat` `tr` elements.
**Code Pattern:**
```html
<div ods-analysis="top10" context="ctx" max="10" sort="-value_field">
    <table>
        <tr ng-repeat="(i, item) in top10.results">
            <td>{{ i + 1 }}</td>
            <td>{{ item.x }}</td>
            <td>{{ item.value_field }}</td>
        </tr>
    </table>
</div>
```

### Animated KPI
**Logic:** Use `ods-timer` to increment a counter variable until it matches the real value.
**Code Pattern:**
```html
<div ods-aggregation="realValue" ...>
    <ods-timer auto-start="true" delay="50" exec="currentVal = currentVal + step" stop-condition="currentVal >= realValue"></ods-timer>
    {{ currentVal | number }}
</div>
```

### Toggle Display (Switch)
**Logic:** Simple boolean variable toggle.
**Code Pattern:**
```html
<div ng-init="mode='chart'">
    <button ng-click="mode='chart'">Chart</button>
    <button ng-click="mode='table'">Table</button>
    
    <ods-chart ng-if="mode=='chart'"></ods-chart>
    <ods-table ng-if="mode=='table'"></ods-table>
</div>
```

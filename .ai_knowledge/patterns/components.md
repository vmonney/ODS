# ODS UI Components Library

## Cards

### Access Card
**Description:** Visual card with background image and CTA button for navigation.
**Code:**
```html
<a href="#" class="access-card">
    <div class="access-card-container">
        <div class="access-card-img" style="background-image: url('URL');">
            <h3 class="access-card-pretitle">Pretitle</h3>
        </div>
        <div class="access-card-content">
            <h2 class="access-card-title">Title</h2>
            <p>Description text...</p>
        </div>
    </div>
    <div class="access-card-button">
        <div class="access-card-button-content">Go</div>
    </div>
</a>
```

### KPI Card
**Description:** Standard box for displaying a single metric.
**Code:**
```html
<div class="kpi-card">
    <i class="kpi-icon fa fa-icon-name" aria-hidden="true"></i>
    <p class="kpi-title">123</p>
    <p class="kpi-description">Label</p>
</div>
```

### Flip KPI Card
**Description:** KPI card that reveals metadata on hover/click.
**Code:**
```html
<div class="card-flip" ng-init="flipped=false" ng-click="flipped=!flipped" ng-class="{'is-flipped': flipped}">
    <div class="kpi-card card-face card-face-front">
        <!-- Front Content (Number) -->
    </div>
    <div class="kpi-card card-face card-face-back">
        <!-- Back Content (Description) -->
    </div>
</div>
```

### Material Theme Card
**Description:** Clean white card with shadow for charts/maps.
**Variables:** Uses CSS variables for theming (`--primary-hue`, etc.).
**Code:**
```html
<div class="card z-depth-1">
    <div class="card-head">
        <h2 class="title">Card Title</h2>
        <p class="subtitle">Subtitle</p>
    </div>
    <!-- Widget (ods-chart, ods-map) goes here -->
</div>
```

### Catalog Card (Custom)
**Description:** Override default catalog result display.
**Dependencies:** Must be inside `ods-result-enumerator` on a catalog context.
**Code:**
```html
<ods-catalog-card>
    <ods-catalog-card-theme-icon></ods-catalog-card-theme-icon>
    <ods-catalog-card-body>
        <ods-catalog-card-title></ods-catalog-card-title>
        <ods-catalog-card-description></ods-catalog-card-description>
    </ods-catalog-card-body>
    <ods-catalog-card-visualizations></ods-catalog-card-visualizations>
</ods-catalog-card>
```

## Buttons

### Basic Button
**Code:** `<button class="basic-button">Label</button>`

### Go Back Button
**Code:**
```html
<a href="#" class="button-go-back">
    <i class="fa fa-long-arrow-left"></i> Back
</a>
```

### See More / Toggle
**Code:**
```html
<button class="button-see-more" ng-click="show=!show">
    <span ng-if="!show">See more</span>
    <span ng-if="show">See less</span>
</button>
```

## Inputs

### Switch Toggle
**Description:** Checkbox styled as a toggle switch.
**Code:**
```html
<label class="switch">
    <input class="switch-input" type="checkbox" ng-model="myVar">
    <span class="switch-button"></span>
</label>
```

### Switch Group (On/Off)
**Code:**
```html
<label class="switch">
    <input class="switch-input" type="checkbox">
    <div class="switch-button">
        <span class="switch-button-left">OFF</span> 
        <span class="switch-button-right">ON</span>
    </div>
</label>
```

## Filters UI

### Filter Drawer (Modal)
**Description:** Sidebar modal for mobile/clean filters.
**Code Pattern:**
```html
<div class="rightmodal">
    <div class="backdrop" ng-click="open=false" ng-class="{'backdrop-active':open}"></div>
    <div class="cl-modal" ng-class="{'cl-modal-active':open}">
        <!-- Content -->
    </div>
</div>
```

### Accordion Filter
**Description:** Collapsible filter section.
**Code:**
```html
<section class="accordion" ng-init="isOpen=false">
    <button class="accordion-button" ng-click="isOpen=!isOpen">
        Filters <i class="fa" ng-class="{'fa-angle-up': isOpen, 'fa-angle-down': !isOpen}"></i>
    </button>
    <div class="accordion-content" ng-class="{'is-open': isOpen}">
        <ods-facets context="ctx"></ods-facets>
    </div>
</section>
```

## Icons
**Usage:**
*   **FontAwesome:** `<i class="fa fa-icon-name"></i>` (Standard)
*   **IcoFont:** `<i class="icofont-icon-name"></i>` (Requires CSS import)
*   **RemixIcon:** `<i class="ri-icon-name"></i>` (Requires CSS import)
*   **Bootstrap Icons:** `<i class="bi-icon-name"></i>` (Requires CSS import)
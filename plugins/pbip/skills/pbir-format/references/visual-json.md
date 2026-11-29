# visual.json Reference

The most important and complex file in PBIR. Each visual on a report page has one. It defines what visual type to render, what data to bind, how to format it, and where to position it on the page.

**Location:** `Report.Report/definition/pages/[PageName]/visuals/[VisualName]/visual.json`

## Top-Level Structure

```json
{
  "$schema": "...visualContainer/2.7.0/schema.json",
  "name": "sales_line_chart",
  "position": {"x": 100, "y": 50, "z": 1000, "width": 400, "height": 300, "tabOrder": 0},
  "visual": {
    "visualType": "lineChart",
    "query": {
      "queryState": {},
      "sortDefinition": {}
    },
    "objects": {},
    "visualContainerObjects": {},
    "drillFilterOtherVisuals": true
  },
  "filterConfig": {}
}
```

## Position

```json
"position": {"x": 100, "y": 50, "z": 1000, "width": 400, "height": 300, "tabOrder": 0}
```

- `x`, `y` -- top-left corner in pixels (can be fractional)
- `z` -- layer order (higher = front); common values: 0, 1000, 2000, 3000, 5000, 8000, 15000
- `tabOrder` -- keyboard navigation order (optional; can differ from z)

## Expression Syntax

All formatting values in visual.json use `expr` wrappers with type-specific suffixes. Theme JSON uses bare values instead.

| Type | Syntax | Notes |
|------|--------|-------|
| String | `{"expr": {"Literal": {"Value": "'smooth'"}}}` | Inner single quotes required |
| Double | `{"expr": {"Literal": {"Value": "14D"}}}` | `D` suffix -- most common for font sizes, percentages |
| Integer | `{"expr": {"Literal": {"Value": "14L"}}}` | `L` suffix -- pixel counts, enum values |
| Decimal | `{"expr": {"Literal": {"Value": "2.4M"}}}` | `M` suffix -- money/decimal precision |
| Boolean | `{"expr": {"Literal": {"Value": "true"}}}` | Lowercase, no quotes, no suffix |
| DateTime | `{"expr": {"Literal": {"Value": "datetime'2024-01-15T00:00:00.0000000'"}}}` | Single-quoted datetime string (closing `'` required) |
| Color (hex) | `{"expr": {"Literal": {"Value": "'#FF0000'"}}}` | Inner single quotes; 6-digit RGB or 8-digit ARGB |
| Null | `{"expr": {"Literal": {"Value": "null"}}}` | Lowercase, no quotes, no suffix |
| Theme color | `{"expr": {"ThemeDataColor": {"ColorId": 0, "Percent": 0}}}` | Percent: -1.0 (darker) to 1.0 (lighter), 0 = exact |
| Extension measure | `{"expr": {"Measure": {"Expression": {"SourceRef": {"Schema": "extension", "Entity": "_Fmt"}}, "Property": "Color"}}}` | `"Schema": "extension"` required |

Both `D` and `L` work for whole numbers. Use `D` for font sizes and floating-point contexts, `L` for integer-only contexts (pixel counts, ComparisonKind values).

**Gotchas:** `transparency` uses `D` normally but `L` inside `dropShadow`. `labelPrecision` always uses `L` but `labelDisplayUnits` always uses `D`.

**String escaping:** Single quotes within string literals are doubled: `"'here''s some text'"`. Font families with fallback chains use triple-quote escaping: `"'''Segoe UI Semibold'', helvetica, sans-serif'"`.

**Filter SourceRef gotcha:** In filter `Where` conditions, SourceRef uses `"Source": "alias"` (referencing the alias defined in `From`), NOT `"Entity"`. This differs from query projections which use `"Entity"`.

## Field Reference Patterns

Six patterns for referencing fields in queries and expressions:

| Pattern | Syntax |
|---------|--------|
| Column | `{"Column": {"Expression": {"SourceRef": {"Entity": "Table"}}, "Property": "Column"}}` |
| Measure (model) | `{"Measure": {"Expression": {"SourceRef": {"Entity": "Table"}}, "Property": "Measure"}}` |
| Measure (extension) | `{"Measure": {"Expression": {"SourceRef": {"Schema": "extension", "Entity": "Table"}}, "Property": "Measure"}}` |
| Aggregation | `{"Aggregation": {"Expression": {"Column": {"Expression": {"SourceRef": {"Entity": "Table"}}, "Property": "Col"}}, "Function": 0}}` |
| Hierarchy level | `{"HierarchyLevel": {"Expression": {"Hierarchy": {"Expression": {"SourceRef": {"Entity": "Table"}}, "Hierarchy": "Name"}}, "Level": "Level"}}` |
| SparklineData | `{"SparklineData": {"Measure": {"Measure": {...}}, "Groupings": [{"Column": {...}}]}}` |

**Aggregation function codes (QueryAggregateFunction):** 0=Sum, 1=Average, 2=DistinctCount, 3=Min, 4=Max, 5=Count, 6=Median, 7=StandardDeviation, 8=Variance

## Query Roles by Visual Type

| Visual Type | Query Roles |
|-------------|-------------|
| card | Values |
| cardVisual (new card) | Data |
| tableEx | Values |
| pivotTable | Rows, Columns, Values |
| slicer | Values |
| advancedSlicerVisual | Values |
| listSlicer | Values (rendered in Desktop 26.10, 2026-10-19) |
| ganttChart (preview) | Category, Task, StartDate, EndDate, Progress, Columns, Tooltips (see Gantt Chart; no `TaskId` in Desktop 26.10) |
| pieChart / donutChart | Category, Y |
| lineChart | Category, Y (also Y2 for combo) |
| areaChart / stackedAreaChart / hundredPercentStackedAreaChart | Category, Y (also Series) |
| barChart / clusteredBarChart / hundredPercentStackedBarChart | Category, Y |
| columnChart / clusteredColumnChart / hundredPercentStackedColumnChart | Category, Y |
| lineClusteredColumnComboChart | Category, Y (columns), Y2 (line) |
| lineStackedColumnComboChart | Category, Y (stacked columns), Y2 (line) |
| ribbonChart | Category, Y |
| waterfallChart | Category, Y |
| scatterChart | Category, X, Y, Size, Tooltips |
| gauge | Y, TargetValue |
| kpi | Indicator, Goal, TrendLine |
| decompositionTreeVisual | Analyze, ExplainBy |
| textbox | (none -- uses objects.general.paragraphs) |
| shape / actionButton / image | (none -- uses objects for shape/icon/image config) |
| scriptVisual / pythonVisual | Values |
| `PBI_CV_<GUID>` (custom visuals) | varies by visual (Category, Value, etc.) |
| `deneb<GUID>` (Deneb/Vega) | dataset |

**Role names are exact.** The decomposition tree takes `Analyze` and `ExplainBy`, not the plausible
`Analysis` and `Explain`. With the wrong names the projections land nowhere and the visual renders
empty, with nothing to diagnose from the JSON. Verified 2026-08-05.

### Projection Properties

Each projection in `queryState` supports:

| Property | Description |
|----------|-------------|
| `queryRef` | Fully qualified reference (`Table.Field`) -- used internally |
| `nativeQueryRef` | The field's real native name in the model. Not a rename: changing it does not relabel anything |
| `displayName` | The caption the visual renders (optional; falls back to `nativeQueryRef` when absent) |
| `active` | Grid and hierarchy level state. Read the per-visual-type rule below before setting it |

**Table and matrix column captions come from `displayName`.** A projection without one renders its
header as the raw model column name (`ReportWorkspaceName`, not "Workspace"). Because
`nativeQueryRef` is the native name rather than a rename, setting it does not change the caption.
Set `displayName` on every projection whose header text should differ from the model name.
Verified 2026-08-05.

#### `active` by visual type

`active` behaves in opposite ways on the two grid visuals, and neither failure raises an error
anywhere. `pbir validate` passes both, and the only detector is the rendered visual, so check a
grid's columns after any hand edit to its `queryState`.

- **`tableEx`:** never put `active: true` on a projection, and no `showAll` on the Values bucket.
  With `active` on only the first projection, Desktop renders **only that column** and silently
  drops every later one. Desktop-serialized tables carry no `active` at all; `examples/visuals/default/tableEx.json`
  and the K201 `Table_TopCenter.Visual` both omit it. Verified 2026-08-23.
- **`pivotTable`:** row and column levels need `active` on **every** projection. With it on only the
  first, the matrix collapses to one column with expanders instead of a column per level. See
  `examples/visuals/default/pivotTable.json`, where a collapsed level carries `active: false` rather
  than dropping the key. Verified 2026-08-05.
- **Chart grouping roles** (`Category`, `Series`, a slicer's `Values`): `active: true` is what
  Desktop emits and is the normal shape. Carry it through when converting a legacy visual.

Fuller notes on the two grid visuals live in [Matrix/Table Features](#matrixtable-features).

## Field Parameters

A **measure** field parameter dispatches only from a measure well: Values, or a chart's value axis.
Dropped on matrix `Rows` it behaves as a plain text column and the visual fails with "Can't
determine relationships between the fields".

The binding contract, verified 2026-08-23 against Desktop-serialized visuals: the role bucket holds
the **expanded concrete projections**, each carrying `displayName` set to the parameter label, plus
a sibling `fieldParameters` array on the same role bucket.

```json
"Values": {
  "projections": [
    {"field": {"Measure": {"Expression": {"SourceRef": {"Entity": "Sales"}}, "Property": "Revenue"}},
     "queryRef": "Sales.Revenue", "nativeQueryRef": "Revenue", "displayName": "Revenue"},
    {"field": {"Measure": {"Expression": {"SourceRef": {"Entity": "Sales"}}, "Property": "Margin"}},
     "queryRef": "Sales.Margin", "nativeQueryRef": "Margin", "displayName": "Margin"}
  ],
  "fieldParameters": [
    {"parameterExpr": {"Column": {"Expression": {"SourceRef": {"Entity": "Metric Parameter"}},
                                  "Property": "Metric"}},
     "index": 0,
     "length": 2}
  ]
}
```

- `parameterExpr` is a Column reference to the parameter's **display** column
- `index` is where the expanded projections start in the bucket
- `length` is how many of them the parameter owns

Values-as-rows layout on a matrix is a separate setting: `objects.values[0].properties.valuesOnRow`
set to `true`.

Neither `pbir add visual` nor the bundled examples produce this shape, so a field parameter has to
be hand-authored. Binding the parameter's display column directly instead gives a text column, which
is the failure above.

## objects vs visualContainerObjects

Both live inside `visual` (not root level of visual.json). See [visual-container-formatting.md](./visual-container-formatting.md) for the full picture.

- **`objects`** -- Visual-specific: dataPoint, legend, categoryAxis, valueAxis, dataLabels, lineStyles, plotArea
- **`visualContainerObjects`** -- Container: title, subTitle, background, border, dropShadow, padding, divider, visualHeader, visualTooltip

Putting container properties in `objects` silently fails. Putting `visualContainerObjects` at root level errors.

**Schema version matters:** Schemas 2.1.0-2.2.0 use `objects` for everything. Schema 2.4.0+ splits them.

## Conditional Formatting

Three distinct patterns:

1. **Measure-based** -- DAX measure returns a color string directly via extension measure reference
2. **FillRule (gradient)** -- `linearGradient2` with min/max, or `linearGradient3` with min/mid/max. Uses `nullColoringStrategy`.
3. **Conditional (rule-based)** -- ComparisonKind conditions (0=Equal, 1=GT, 2=GTE, 3=LTE, 4=LT). Cases evaluated in order; first match wins.

Per-point formatting requires a two-entry array with `matchingOption: 1`. See [conditional-formatting.md](./schema-patterns/conditional-formatting.md) for full patterns.

### Selector Types

| Type | Syntax | Purpose |
|------|--------|---------|
| (none) | No `selector` key | Applies to entire visual |
| metadata | `{"metadata": "Sales.Revenue"}` | Specific column/measure |
| id | `{"id": "default"}` | Named instance (also: `"selection:selected"`, `"interaction:hover"`, `"interaction:press"`) |
| dataViewWildcard | `{"data": [{"dataViewWildcard": {"matchingOption": 1}}]}` | Per-point formatting |
| scopeId | `{"data": [{"scopeId": {"Comparison": {...}}}]}` | Specific data point value |

matchingOption: `0` = identities + totals (series-level), `1` = per data point, `2` = totals only. Selectors can be combined. `hierarchyMatching` is an optional property on the selector object that controls hierarchy level matching (`0` = leaf levels only, `1` = all levels matched). See [selectors.md](./schema-patterns/selectors.md) for full details.

## Sort Definition

```json
"sortDefinition": {
  "sort": [{
    "field": {"Measure": {"Expression": {"SourceRef": {"Entity": "Sales"}}, "Property": "Revenue"}},
    "direction": "Descending"
  }],
  "isDefaultSort": true
}
```

Direction: `"Ascending"` or `"Descending"`. See [sort-visuals.md](./sort-visuals.md).

## Visual filterConfig

`filterConfig` lives at the **root level** of visual.json (sibling to `visual`, not nested inside it):

```json
{
  "name": "my_visual",
  "position": {...},
  "visual": {...},
  "filterConfig": {
    "filters": [{
      "name": "e7466b66be105b916228",
      "field": {"Column": {"Expression": {"SourceRef": {"Entity": "Date"}}, "Property": "Month"}},
      "type": "Categorical"
    }]
  }
}
```

Nesting it inside `visual` gives `SCHEMA_ERROR ... ('filterConfig' was unexpected)`. This is one of
the few structural mistakes `pbir validate` does catch, so it fails fast rather than silently.

Filter types: `"Categorical"`, `"Advanced"`. See [filter-pane.md](./filter-pane.md) for all filter types and patterns.

## Slicer Default Selected Values

To set a slicer's default selected values (what it opens with pre-selected), store the selection in `objects.general.properties.filter` — **not** `filterConfig`. This is distinct from `filterConfig` which filters the data going *into* the slicer.

```json
"visual": {
  "objects": {
    "general": [{
      "properties": {
        "filter": {
          "filter": {
            "Version": 2,
            "From": [{"Name": "d", "Entity": "Date", "Type": 0}],
            "Where": [{
              "Condition": {
                "In": {
                  "Expressions": [{
                    "Column": {
                      "Expression": {"SourceRef": {"Source": "d"}},
                      "Property": "Calendar Month (ie Jan)"
                    }
                  }],
                  "Values": [
                    [{"Literal": {"Value": "'Jan'"}}],
                    [{"Literal": {"Value": "'Feb'"}}]
                  ]
                }
              }
            }]
          }
        }
      }
    }]
  }
}
```

**Key distinction:**
- `filterConfig.filters[]` — filter pane filters that constrain the data feeding the slicer
- `objects.general.properties.filter` — the slicer's pre-selected default values

## Slicer Formatting

**Dropdown mode lives under `data`, not `general`.** Set `objects.data[0].properties.mode` to
`'Dropdown'`. Setting `mode` on `general` leaves the slicer as a vertical list, with no error
anywhere.

```json
"objects": {
  "data": [{"properties": {"mode": {"expr": {"Literal": {"Value": "'Dropdown'"}}}}}]
}
```

The slicer's **formatting** object set is `data`, `date`, `dateRange`, `header`, `items`,
`numericInputStyle`, `pendingChangesIcon`, `searchBox`, `selection`, `slider`. `general` does exist
on a slicer, but it carries the pre-selected values and nothing else (see "Slicer Default Selected
Values" above), so a formatting property put there is simply dropped.

Two companions from the same build: give a slicer its own `header.text` rather than a visual title,
and at least **76px** of height, or the header or the selector clips. Verified 2026-08-05.

See `examples/visuals/default/slicer-dropdown.json` for the whole shape.

### The list slicer (`listSlicer`) in dropdown mode

The newer list slicer spells it differently: a boolean `dropdownMode` under `data`, not the classic
slicer's `mode = 'Dropdown'`. Single select is two booleans under `selection`. Default values go in
`objects.general[0].properties.filter`, the same `In` filter as the classic slicer above. Its
formatting objects for the dropdown are `selectionBox` (the closed box and placeholder), `pills`
(the selected values), `dropdownButton` and `dropdownMenu`. A visual-level measure filter such as
"Release Count is not blank" goes in `filterConfig` (below) and leaves only values that return data.
This shape rendered in Power BI Desktop 26.10 with the list slicer preview on; the same property
written to the theme (`listSlicer.*.data.dropdownMode`) did not take effect. Verified 2026-10-19.

Retest: set `dropdownMode` in one list slicer's `objects`, apply the change in Desktop and screenshot.

```json
"objects": {
  "data": [{"properties": {"dropdownMode": {"expr": {"Literal": {"Value": "true"}}}}}],
  "selection": [{"properties": {
    "singleSelect": {"expr": {"Literal": {"Value": "true"}}},
    "strictSingleSelect": {"expr": {"Literal": {"Value": "true"}}}
  }}]
}
```

A measure "is not blank" filter, as Desktop writes it:

```json
"filterConfig": {"filters": [{
  "name": "<20 hex>",
  "field": {"Measure": {"Expression": {"SourceRef": {"Entity": "<Table>"}}, "Property": "<Measure>"}},
  "type": "Advanced",
  "filter": {"Version": 2, "From": [{"Name": "m", "Entity": "<Table>", "Type": 0}],
    "Where": [{"Condition": {"Not": {"Expression": {"Comparison": {"ComparisonKind": 0,
      "Left": {"Measure": {"Expression": {"SourceRef": {"Source": "m"}}, "Property": "<Measure>"}},
      "Right": {"Literal": {"Value": "null"}}}}}}}]},
  "howCreated": "User"
}]}
```

## Gantt Chart

The native Gantt (`ganttChart`, an October 2026 preview) as it rendered in Power BI Desktop 26.10.
The roles, selectors and defaults below were read from Desktop's own bundle
(`WebView2Resources\minerva\scripts\desktop.GanttChartVisual.min.js` and `desktop.min.js`) and
confirmed on the canvas. Verified 2026-10-19.

Retest: bind one Gantt from this section, apply it in Desktop and screenshot it; then search the
bundle for `level:task` and `isCategory` to see whether the selectors or the task-only bars changed.

- **Roles** (`queryState` keys): `Category` (grouping, up to 3 levels, outermost first), `Task`
  (grouping, exactly 1), `StartDate` and `EndDate` (measures, dateTime), `Progress` (measure, 0-1),
  `Columns` (measures, up to 20), `Tooltips`. Microsoft's core visual catalog and pbir 0.9.33 also
  list a `TaskId` role, which Desktop 26.10's Gantt does not declare; leave it unbound. Groupings
  carry `active: true`. A blank `EndDate`, or
  one equal to the start, draws a milestone. The data view is a matrix, Category then Task, top
  1,000 rows.
- **Every measure in the query decides which rows exist.** A task value appears as a row whenever any
  bound measure, conditional-formatting measures included, is non-blank for it. A text column that
  wraps `FORMAT` around a blank returns "" and keeps every task value as an empty row; guard it
  with `IF ( NOT ISBLANK ( x ), FORMAT ( x, ... ) )`, and guard colour measures with a
  `NOT ISEMPTY ( <fact> )` test.
- **Bars and milestones draw on task rows only.** Category rows carry their columns and a
  background band, never a summary bar.
- **Per-level formatting** uses `{"id": "level:level1"}`, `level:level2`, `level:level3` for category
  levels and `{"id": "level:task"}` for task rows, on `row`, `bar`, `progress` and `milestone`.
- **Per-column formatting** (`columnWidth.value`, `horizontalAlignment` on `columnHeaders` and
  `columnValue`) uses `{"metadata": "<queryRef>"}`; the task column's queryRef is the Task field's.
  Per-column widths need `columnHeaders.customColumnWidth = true`. The task column's header text is
  the Task projection's `displayName`.
- **Row height** = round(font px x 1.35) + `columnValue` top and bottom padding. At 9 pt (12 px)
  with `paddingTop` 4 and `paddingBottom` 3 (`individualPadding = true`) that is 23 px. Above the
  first row sit the visual title and subtitle, the column header and the axis: about 91 px with a
  two-tier axis, 117 px with the zoom bar on. Leave about 24 px below the last row, or a scrollbar
  appears.
- **Colour cascade:** a bar, progress fill or milestone uses its own `color` only when its
  `customizeColor` is true; otherwise it takes the row's `row.color`. So one measure on `row.color`
  colours bars and milestones together. Conditional formatting by measure (selector
  `{"data": [{"dataViewWildcard": {"matchingOption": 1}}]}`) reaches **task rows only**, with
  `matchingOption` 0 as well. To colour category rows per value, give `row.color` one static entry
  per value with a `scopeId` selector, the shape Desktop writes for per-value colours:

  ```json
  {"properties": {"color": {"solid": {"color": {"expr": {"Literal": {"Value": "'#14A39A'"}}}}}},
   "selector": {"data": [{"scopeId": {"Comparison": {"ComparisonKind": 0,
     "Left": {"Column": {"Expression": {"SourceRef": {"Entity": "<Table>"}}, "Property": "<Column>"}},
     "Right": {"Literal": {"Value": "'Testing'"}}}}}]}}
  ```

  The row band takes `row.backgroundColor` when `backgroundCustomizeColor` is true and the row
  colour when it is false, at `row.backgroundTransparency`.
- **Defaults worth knowing:** `progress` is a white overlay at 70% transparency over the bar
  (`customizeColor` true); set its `color`, `transparency` 0 and `relativeHeight` (percent of the bar)
  for a solid fill. Bar `height` is in px. Milestones are 12 px diamonds.
- **Axis:** `axis.autoScale` defaults on and then ignores `primaryUnit` and `secondaryUnit`; set it
  false for fixed tiers. Units are `day`, `month` or `year` (secondary also `none`); there is no week
  or quarter. `shadingShow` shades Saturday and Sunday by default. `zoomShow` adds a zoom bar, and
  `zoomMin` / `zoomMax` hold the saved window as epoch milliseconds: absolute dates, so a saved zoom
  only fits the selection it was saved on.

## Card Trend Chart (cardVisual Trend axis)

The core Card's **Trend axis (Preview)** from the November 2026 release. Desktop 2.159 (26.10)
already ships the code in `desktop.CardVisual.min.js`, behind the feature switch
`trendVisualLibrary` (off); the shapes below were saved by that build with the switch forced on, so
retest them on 26.11. pbir 0.9.33's schemas know none of these objects. Verified 2026-11-19.

Retest: on 26.11 or later, put a month column on one card's Trend axis in the Build pane, add a
second measure and a dashed line in the format pane, save, and diff its `visual.json` against the
shapes below; then search `desktop.CardVisual.min.js` for `trend-visual-bar-root` to see whether
the bar chart still skips its labels.

- **Roles**: the card's measure stays in `Data`; the trend field goes in `TrendVisualCategory`
  (a column projection, `active: true`). `Rows` (Categories) still repeats the card, and each copy
  draws its own trend. A sort-by column on the trend field sets the bar or column order.
- **No selector means "Apply settings to: All".** Every trend object below is written that way
  unless it targets one series.
- `trendVisualLibrary`: `show`, `chartType` (`'line'`, `'column'`, `'bar'`, `'map'`),
  `showTooltip`, `legendShow`, `legendPosition`, `legendFontSize`. A second measure on the chart
  (pane: Trend chart > Value) is its own entry:
  `{"properties": {"chartMeasure": {"expr": <Measure>}}, "selector": {"data": [{"dataViewWildcard": {"matchingOption": 0}}], "metadata": "<Entity>.<card measure>", "id": "field-<guid>", "order": 0}}`.
- `cartesianTrendVisual`: `showXAxis`, `categoryAxisFontSize`, `categoryAxisColor`,
  `categoryAxisPreferredCategoryWidth` (pane: Minimum category width; too wide adds a scroll bar),
  `categoryAxisMaxMarginFactor`, `showYAxis`, `valueAxisStart`, `valueAxisEnd`,
  `valueAxisFontSize`, `showDataLabels`, `dataLabel*`.
- `lineTrendVisual`: `lineStyle` (`'dashed'`), `lineWidth`, `lineColor`, `lineShape`, `fillArea`,
  `showMarkers`, `markerShape`, `dataLabelPosition`. One series (pane: Lines > Apply settings to)
  takes `{"metadata": "<Entity>.<card measure>", "id": "<the added measure's field id>"}`.
- `barColumnTrendVisual`: `columnColor`. In 2.159 the **bar** chart renders through a standalone
  path: bars only, fixed `#0078D4`, no category or data labels whatever is set. Columns honour it.
- `shapeMapTrendVisual`: one entry with `mapType: 'australia.states.topo'`, and one with
  `map: {geoJson: {type: 'shared', name: 'australia.states.topo', content: {"expr": {"ResourcePackageItem": {"PackageName": "ShapeMap", "PackageType": 2, "ItemName": "australia.states.topo"}}}}}`.
  report.json needs the SharedResources item
  `{"name": "australia.states.topo", "path": "Shapemaps/australia.states.topo.json", "type": "ShapeMap"}`
  and the file under `StaticResources/SharedResources/Shapemaps/`.
- Layout: the trend chart takes the image slot. `layout.contentOrder`
  `'callout_referenceLabel_image'` is the pane's "Callout, reference label, trend chart";
  `layout.collage` `'Default'` gives the third part its own column (Vertical) or row (Horizontal);
  `calloutSize` takes `{"id": "default"}`. Cards > Arrangement: Horizontal writes
  `referenceLabelLayout.position` `'right'` with the default selector.
- Callout beside a reference label: Callout > Vertical alignment writes `layout.alignment`
  (`'top'`, `'middle'` the default, `'bottom'`) into the layout entry with **no** selector; put in
  the `calloutSize` entry (default selector) it is ignored. Callout > Padding writes
  `cardCalloutArea`: `paddingUniform`, or `paddingIndividual: true` with `paddingTop` (a guessed
  `topMargin` is dropped on save). The reference labels carry 4px of padding of their own, so
  `'top'` plus `paddingTop` 6 sets the callout label level with the reference label title.
- Multi-category: `smallMultiplesLayout.orientation` `2D` lays the copies out horizontally, and
  `titleOrientation` `1D` writes the category header text horizontally.

## Slicer Sync Groups

Slicers on different pages can be synced so they share the same selection. This is configured in `visual.syncGroup` inside the slicer's visual.json:

```json
"visual": {
  "visualType": "slicer",
  "query": {...},
  "syncGroup": {
    "groupName": "Calendar Month (ie Jan)1",
    "fieldChanges": true,
    "filterChanges": true
  },
  "drillFilterOtherVisuals": true
}
```

- `groupName` -- slicers with the same groupName sync across pages
- `fieldChanges` -- sync when the bound field changes
- `filterChanges` -- sync when the filter selection changes

All slicers in the same `groupName` must bind to the same field. The groupName is typically auto-generated from the field name but can be anything.

## Visual Interactions

Visual interactions control cross-filtering between visuals on a page. Configured in **page.json** (not report.json):

```json
"visualInteractions": [
  {"source": "slicer_visual_name", "target": "chart_visual_name", "type": "NoFilter"},
  {"source": "chart_a_name", "target": "chart_b_name", "type": "NoFilter"}
]
```

`type` is `"DataFilter"`, `"HighlightFilter"`, `"NoFilter"` or `"Default"`. Any other value is a
schema error, and a report with `"Highlight"` entries fails to open in Power BI Desktop. See
[page.md, visualInteractions](page.md#visualinteractions) for what each does.

List only the pairs that should differ from the default. By default a click cross-highlights
visuals such as column and bar charts, and cross-filters line charts, scatter charts and maps.
`defaultFilterActionIsDataFilter: true` in report.json makes clicks filter instead of highlight.

## Drill-Down Propagation

`drillFilterOtherVisuals` is a boolean on the visual's `visual` object (sibling to `visualType`). It controls whether drilling into a hierarchy re-filters other visuals on the page.

```json
"visual": {
  "visualType": "barChart",
  "drillFilterOtherVisuals": true,
  ...
}
```

Two behaviors that are easy to conflate:

- `drillFilterOtherVisuals: true` -- drilling a hierarchy level re-filters the rest of the page, behaving like a data-point click; `false` isolates the drill to that visual. Desktop writes this flag explicitly per visual, so read the value on the visual you are editing rather than assuming a global default
- `visualInteractions` (page.json) -- controls on-click cross-filter mode (Default/DataFilter/HighlightFilter/NoFilter). Both settings must align; a `true` drill flag still respects any `NoFilter` interaction pairs for that visual

Do not confuse `drillFilterOtherVisuals` (same-page hierarchy walk) with drillthrough (navigates to a separate page via `visualLink.type: "Drillthrough"`).

Cross-filter also carries the source visual's `filterConfig` to target visuals for the duration of the selection. If an unwanted filter travels during cross-filter, the fix is either a `NoFilter` pair in `visualInteractions` or moving the filter to page level.

## Table/Matrix Column Widths

Column widths in tables and matrices are set via the `columnWidth` object with a `metadata` selector targeting the specific column:

```json
"columnWidth": [
  {
    "properties": {
      "value": {"expr": {"Literal": {"Value": "215D"}}}
    },
    "selector": {"metadata": "Orders.Order Lines"}
  },
  {
    "properties": {
      "value": {"expr": {"Literal": {"Value": "150D"}}}
    },
    "selector": {"metadata": "Customers.Account Type"}
  }
]
```

Each entry sets the width for one column, identified by `metadata` selector using `Table.Column` format.

**To fill the visual instead**, set the column headers' auto-size behaviour to grow to fit; each
column keeps its content width and the spare width is shared out, so a narrow `#` column stays
narrow:

```json
"columnHeaders": [{"properties": {
  "autoSizeColumnWidth": {"expr": {"Literal": {"Value": "true"}}},
  "columnAdjustment": {"expr": {"Literal": {"Value": "'growToFit'"}}}
}}]
```

`columnAdjustment` also takes `'fitToContent'` (the default look, columns as wide as their
content) and `'fixedWidth'`.

**Per-column alignment goes in `columnFormatting`, not `columnHeaders`.** A `columnHeaders` entry
with a `metadata` selector and `alignment` is accepted and does nothing: the header stays left over
right-aligned figures. The table's "Specific column" settings live in `columnFormatting`, and
`styleHeader` carries the alignment to the header:

```json
"columnFormatting": [{
  "properties": {
    "alignment": {"expr": {"Literal": {"Value": "'Right'"}}},
    "styleHeader": {"expr": {"Literal": {"Value": "true"}}},
    "styleValues": {"expr": {"Literal": {"Value": "true"}}}
  },
  "selector": {"metadata": "_Measures.Cost per Ticket"}
}]
```

Both observed on a published `tableEx` in the Power BI service, 1 Nov 2026.

## Visual Groups

Visuals can be grouped into a container that moves and resizes as a unit. A group visual uses `visualGroup` instead of `visual`:

```json
{
  "$schema": "...visualContainer/2.7.0/schema.json",
  "name": "my_group",
  "position": {"x": 0, "y": 0, "z": 0, "width": 800, "height": 400},
  "visualGroup": {
    "displayName": "KPI Section",
    "groupMode": "ScaleMode",
    "objects": {
      "background": [...],
      "general": [...],
      "lockAspect": [...]
    }
  }
}
```

Child visuals reference the group via `parentGroupName`:

```json
{
  "name": "card_in_group",
  "position": {"x": 10, "y": 10, "z": 1, "width": 200, "height": 100},
  "parentGroupName": "my_group",
  "visual": {
    "visualType": "card",
    ...
  }
}
```

- `groupMode`: `"ScaleMode"` (contents scale with group) or `"ScrollMode"` (contents scroll)
- `visual` and `visualGroup` are mutually exclusive -- a visual.json has one or the other
- Group objects are limited to `background`, `general`, `lockAspect`

## Hiding Visuals and Fields

### Hiding an entire visual

Set `isHidden: true` at the root level of visual.json (outside `visual`):

```json
{
  "name": "hidden_slicer",
  "position": {...},
  "visual": {...},
  "isHidden": true
}
```

Hidden visuals still exist and process data, but aren't rendered. Common for bookmarks that toggle visibility, or for slicers that drive cross-filtering without being shown.

### Hiding fields from the visual

Individual fields can be hidden from display while still being used in calculations. This is done by omitting them from the visual's query projections -- if a field isn't in `queryState`, it won't show. The field can still be referenced in extension measures or filters.

## Chart Element Formatting

Common chart formatting properties in `objects`. These use the standard expr wrapper pattern.

### Data Labels

```json
"labels": [{
  "properties": {
    "show": {"expr": {"Literal": {"Value": "true"}}},
    "fontSize": {"expr": {"Literal": {"Value": "10D"}}},
    "color": {"solid": {"color": {"expr": {"ThemeDataColor": {"ColorId": 0, "Percent": -0.3}}}}},
    "labelDisplayUnits": {"expr": {"Literal": {"Value": "1000D"}}},
    "labelPrecision": {"expr": {"Literal": {"Value": "1L"}}}
  }
}]
```

`labelDisplayUnits`: `0D` (auto), `1D` (none), `1000D` (thousands), `1000000D` (millions), `1000000000D` (billions).

### Axis Titles

On `categoryAxis` and `valueAxis` the property that sets the axis title is `titleText`.

```json
"valueAxis": [{
  "properties": {
    "showAxisTitle": {"expr": {"Literal": {"Value": "true"}}},
    "titleText": {"expr": {"Literal": {"Value": "'Revenue (AUD)'"}}},
    "titleFontSize": {"expr": {"Literal": {"Value": "10D"}}}
  }
}]
```

With the wrong name Power BI ignores the value and falls back to the auto-generated concatenation of
every measure on that axis, which is how an axis ends up labelled "Revenue and Cost and Margin". The
fallback looks deliberate rather than broken, so it survives review. Companion properties:
`titleFontSize`, `titleColor`, `titleFontFamily`. `showAxisTitle` only toggles visibility; it does
not carry text. Verified 2026-07-29.

### Markers (line/area charts)

```json
"markers": [{
  "properties": {
    "show": {"expr": {"Literal": {"Value": "true"}}},
    "markerSize": {"expr": {"Literal": {"Value": "8D"}}},
    "borderShow": {"expr": {"Literal": {"Value": "false"}}}
  }
}]
```

### Line Styles

```json
"lineStyles": [{
  "properties": {
    "strokeWidth": {"expr": {"Literal": {"Value": "3D"}}},
    "lineChartType": {"expr": {"Literal": {"Value": "'smooth'"}}},
    "showMarker": {"expr": {"Literal": {"Value": "true"}}},
    "segmentGradient": {"expr": {"Literal": {"Value": "false"}}}
  }
}]
```

`lineChartType`: `'smooth'`, `'straight'`, `'stepped'`.

**Markers without a line** (a scatter out of a `lineChart`): set `strokeWidth` to `0D` and
`showMarker` to true on a per-series entry.

```json
"lineStyles": [{
  "properties": {"strokeWidth": {"expr": {"Literal": {"Value": "0D"}}},
                 "showMarker": {"expr": {"Literal": {"Value": "true"}}}},
  "selector": {"metadata": "Sales.Revenue"}
}]
```

The `metadata` selector is what makes it per series; without it the setting applies to every series
on the chart. Verified 2026-07-29.

### Bar/Column Borders

Data point borders on bar/column charts:

```json
"dataPoint": [{
  "properties": {
    "fill": {"solid": {"color": {"expr": {"ThemeDataColor": {"ColorId": 0, "Percent": 0}}}}},
    "showAllDataPoints": {"expr": {"Literal": {"Value": "true"}}}
  }
}]
```

Border styling is typically controlled via the theme rather than per-visual.

## Analytics Lines

Line and bar charts support reference lines, trend lines, error bars, and forecasts. These live in `objects` under type-specific property names.

### Reference Lines

```json
"y1AxisReferenceLine": [{
  "properties": {
    "show": {"expr": {"Literal": {"Value": "true"}}},
    "value": {"expr": {"Literal": {"Value": "50000D"}}},
    "lineColor": {"solid": {"color": {"expr": {"Literal": {"Value": "'#D64550'"}}}}},
    "transparency": {"expr": {"Literal": {"Value": "0D"}}},
    "style": {"expr": {"Literal": {"Value": "'dashed'"}}},
    "position": {"expr": {"Literal": {"Value": "'front'"}}},
    "dataLabelShow": {"expr": {"Literal": {"Value": "true"}}}
  }
}]
```

Also available: `xAxisReferenceLine`, `referenceLine` (some chart types).

### Trend Lines

```json
"trend": [{
  "properties": {
    "show": {"expr": {"Literal": {"Value": "true"}}},
    "lineColor": {"solid": {"color": {"expr": {"ThemeDataColor": {"ColorId": 0, "Percent": 0}}}}},
    "transparency": {"expr": {"Literal": {"Value": "20D"}}},
    "style": {"expr": {"Literal": {"Value": "'dashed'"}}}
  }
}]
```

### Error Bars/Bands

```json
"error": [{
  "properties": {
    "enabled": {"expr": {"Literal": {"Value": "true"}}},
    "barColor": {"solid": {"color": {"expr": {"ThemeDataColor": {"ColorId": 1, "Percent": 0.4}}}}},
    "barWidth": {"expr": {"Literal": {"Value": "2L"}}}
  },
  "selector": {"metadata": "Sales.Revenue"}
}]
```

Error bars can use measure-driven bounds via `errorRange.explicit.lowerBound` / `upperBound`.

### Forecast (line charts)

```json
"forecast": [{
  "properties": {
    "show": {"expr": {"Literal": {"Value": "true"}}},
    "forecastLength": {"expr": {"Literal": {"Value": "3L"}}},
    "confidenceBandStyle": {"expr": {"Literal": {"Value": "'fill'"}}},
    "confidenceLevel": {"expr": {"Literal": {"Value": "95D"}}}
  }
}]
```

### Which charts support which analytics

| Analytics | lineChart | barChart/columnChart | areaChart | scatterChart | comboChart |
|-----------|-----------|---------------------|-----------|--------------|------------|
| `y1AxisReferenceLine` | yes | yes | yes | yes | yes |
| `xAxisReferenceLine` | yes | yes | yes | yes | yes |
| `trend` | yes | yes | yes | yes | yes |
| `error` | yes | yes | -- | -- | yes |
| `forecast` | yes | -- | -- | -- | -- |
| `anomalyDetection` | yes | -- | -- | -- | -- |

## Matrix/Table Features

Two render-layer behaviours that are not visible in the JSON: a grid drops or collapses columns when
`active` is wrong on its projections (see "`active` by visual type" above), and a table trims leading
ASCII spaces from row labels, so indented row hierarchies need U+00A0 instead. The indentation rule
is in `reports:pbi-report-design`, `references/tables-and-matrices.md`.

### Expansion States (pivotTable)

Controls which hierarchy levels are expanded when the report loads. Lives as a sibling of `objects` inside `visual`:

```json
"visual": {
  "visualType": "pivotTable",
  "expansionStates": [{
    "roles": ["Rows"],
    "levels": [
      {
        "queryRefs": ["Products.Type"],
        "identityKeys": [{"Column": {"Expression": {"SourceRef": {"Entity": "Products"}}, "Property": "Type"}}],
        "isPinned": true
      },
      {
        "queryRefs": ["Products.Subtype"],
        "isCollapsed": true,
        "identityKeys": [{"Column": {"Expression": {"SourceRef": {"Entity": "Products"}}, "Property": "Subtype"}}],
        "isPinned": true
      }
    ],
    "root": {}
  }],
  "objects": {...}
}
```

- `roles`: `"Rows"` or `"Columns"`
- `isCollapsed: true` -- level starts collapsed
- `isPinned: true` -- persists expansion across interactions

### Sub-Totals (pivotTable)

```json
"subTotals": [
  {
    "properties": {
      "rowSubtotals": {"expr": {"Literal": {"Value": "true"}}},
      "columnSubtotals": {"expr": {"Literal": {"Value": "true"}}}
    }
  },
  {
    "properties": {
      "bold": {"expr": {"Literal": {"Value": "true"}}},
      "fontColor": {"solid": {"color": {"expr": {"ThemeDataColor": {"ColorId": 0, "Percent": -0.3}}}}}
    },
    "selector": {"id": "Row"}
  }
]
```

Selector IDs: `"Row"` or `"Column"` for independent row/column subtotal styling.

### Sparkline Formatting (tableEx / pivotTable)

The `SparklineData` field reference adds the sparkline to the query. The `sparklines` formatting object in `objects` styles it:

```json
"sparklines": [{
  "properties": {
    "dataColor": {"solid": {"color": {"expr": {"Literal": {"Value": "'#8D9EA7'"}}}}},
    "markers": {"expr": {"Literal": {"Value": "144D"}}},
    "markerColor": {"solid": {"color": {"expr": {"Literal": {"Value": "'#8D9EA7'"}}}}},
    "strokeWidth": {"expr": {"Literal": {"Value": "2L"}}}
  },
  "selector": {"metadata": "SparklineData(Comparison.AOP MTD vs. Gross Sales (D)_[Date.Workdays MTD])"}
}]
```

The `selector.metadata` must match the exact `queryRef` of the SparklineData projection. `markers` is a bitmask (144D = show first + last markers).

### Per-Column Formatting (tableEx / pivotTable)

```json
"columnFormatting": [{
  "properties": {
    "labelDisplayUnits": {"expr": {"Literal": {"Value": "1000000D"}}},
    "formatString": {"expr": {"Literal": {"Value": "'$#,##0.00'"}}},
    "alignment": {"expr": {"Literal": {"Value": "'right'"}}}
  },
  "selector": {"metadata": "Sales.Revenue"}
}]
```

Can also include `dataBars` and `fontColor` per column. Each entry targets one column via `metadata` selector.

## Small Multiples

Many chart types support small multiples -- a grid of the same chart broken out by a dimension. The query role is `Rows`, which Desktop labels "Small multiples"; there is no `SmallMultiples` role. `Series` (the legend) overlays series in a single frame; `Rows` partitions into a grid. The `smallMultiplesLayout` object in `objects` only takes effect when the `Rows` role is populated. (Role name from Desktop 26.10's chart capabilities and Microsoft's core visual catalog 0.1.1. Verified 2026-10-27.)

```json
"query": {
  "queryState": {
    "Category": {"projections": [...]},
    "Y": {"projections": [...]},
    "Rows": {"projections": [{"field": {"Column": {"Expression": {"SourceRef": {"Entity": "Products"}}, "Property": "Category"}}}]}
  }
}
```

```json
"smallMultiplesLayout": [{
  "properties": {
    "gridLineType": {"expr": {"Literal": {"Value": "'inner'"}}},
    "backgroundTransparency": {"expr": {"Literal": {"Value": "0D"}}}
  }
}]
```

Supported on: lineChart, areaChart, barChart, columnChart, comboChart, and their stacked/100% variants.

Features that are inert once a visual is trellised (do not add analytics overlays expecting them to work): total labels for stacked charts, trend lines, forecasting, zoom sliders, line high-density sampling, concatenate axis labels, hierarchical axis, scroll-to-load-more.

## Related

- [visual-container-formatting.md](./visual-container-formatting.md) -- objects vs visualContainerObjects
- [schema-patterns/expressions.md](./schema-patterns/expressions.md) -- Full expression type reference
- [schema-patterns/selectors.md](./schema-patterns/selectors.md) -- Selector deep-dive
- [schema-patterns/conditional-formatting.md](./schema-patterns/conditional-formatting.md) -- Conditional formatting patterns
- [sort-visuals.md](./sort-visuals.md) -- Sort configuration
- [filter-pane.md](./filter-pane.md) -- Filter types and default values
- [textbox.md](./textbox.md) -- Textbox-specific patterns

## External

- [SQLBI: The 3-30-300 Rule for Better Reports](https://www.sqlbi.com/articles/introducing-the-3-30-300-rule-for-better-reports/) -- report design principles (3 visuals, 30 seconds, 300px)
- [Data Goblins: Report Checklist](https://data-goblins.com/report-checklist) -- comprehensive pre-deployment checklist (layout, accessibility, testing, UX, handover, documentation, training)
- [Data Goblins: Report Requirements](https://data-goblins.com/power-bi/report-requirements) -- gathering requirements before building
- [Data Goblins: Solving Problems with Power BI](https://data-goblins.com/power-bi/solving-problems) -- framing reports around business problems, not data

## mobile.json

Each visual folder can optionally contain a `mobile.json` file alongside `visual.json`. It defines the visual's position and formatting overrides for mobile layout. Structure mirrors `visual.json` position fields but with mobile-specific coordinates.

**Location:** `definition/pages/[PageName]/visuals/[VisualName]/mobile.json`

Mobile layout is configured in PBI Desktop's mobile view. External editing is supported but rarely needed.

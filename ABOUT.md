---
documentationVersion: 1
visuallyjsVersion: 2
ready: true
---

# Scatter and bubble charts in Svelte

Explore six interactive scatter and bubble chart examples featuring multiple data series, inverted axes, variable bubble sizes, custom SVG markers, individual data point markers using national flags, crosshairs and interactive tooltips.

> **For coding agents.** This guide explains how the starter works and where to make changes. If you already have it running, jump to [Architecture](#architecture).

## Architecture

Each gallery entry pairs a chart type with its own series and data source. A scatter point uses two measurements for position. A bubble adds a third measurement to determine size.

[examples.js](src/examples.js) exports the component and options for each entry. The each block in App renders `chart.component` and forwards the selected options and data source.

## Project structure

- [App](src/App.svelte) composes the views and binds their inputs.
- [configs/basic-bubble.js](src/configs/basic-bubble.js) — The default export maps sugar and fat to the axes and obesity to the bubble value.
- [Global styles](src/index.css) provide the entry point for the layout and theme.

## Initialisation

[main.js](src/main.js) imports the stylesheet and mounts `App` on the `root` element in [index.html](index.html). [Vite](vite.config.js) compiles Svelte components with the Svelte plugin. The example options use root-relative URLs for the bundled chart data.

## Data model

This series configuration uses fields from the [local data](public/data/chart/sugar-fat-obesity.json).

```js
series:[
        {
            xAxisField:"sugar",
            yAxisField:"fat",
            valueField:"obesity",
            color:"pink"
        }
    ]
```

In [basic-bubble.js](src/configs/basic-bubble.js), sugar maps to the horizontal axis, fat to the vertical axis and obesity to bubble size. The tooltip also reads the country name from the record.

## Rendering

The component field in each example selects `ScatterChartComponent` or `BubbleChartComponent`. Flag markers use a remote image URL.

## User interactions

Hover over a bubble in the sugar and fat example. Its tooltip format reads the three measurements from the point. Compare the values with the [source records](public/data/chart/sugar-fat-obesity.json). The axis crosshairs help locate the two position values.

## Custom functionality

Each configuration owns its series and marker settings. Data field names must match the corresponding JSON records.

## Extending the application

Change the series colour in [basic-bubble.js](src/configs/basic-bubble.js). Check that the bubble positions and tooltip values remain unchanged, then compare a separate scatter example to verify that its marker settings are independent.

## Related documentation

See [Building a chart](https://visuallyjs.com/docs/charts/building-a-chart?lib=svelte) for component setup and [Chart CSS](https://visuallyjs.com/docs/charts/css?lib=svelte) for styling.

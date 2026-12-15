# Carton Section Prototype — PDS

An interactive HTML prototype of the **Carton** section from the PDS Packaging & Presentation screen. It shows how carton details are entered for each product option, for both the **Online** and **Retail** channels.

The layout follows the PDS Figma file:

- Carton grid: [node 902:35090](https://www.figma.com/design/1vXw3BWjyQStx1XYcnOv3a/PDS?node-id=902-35090)
- Non-standard carton panel: [node 900:34493](https://www.figma.com/design/1vXw3BWjyQStx1XYcnOv3a/PDS?node-id=900-34493)

It is a prototype only: data lives in the page and nothing is saved or sent anywhere.

## Opening it

Open `Carton Section Prototype — PDS.html` in a browser. There is no build step or server.

Keep the `assets/` folder next to the HTML file, because the chevron icons load from it. The heading chevron uses Font Awesome from a CDN, so that one icon needs an internet connection.

## What it does

Each option (`01 - S`, `02 - M`, `03 - L`) has a **Units** value and a **Carton Type** for each channel.

- **Select rows.** Tick a row's checkbox, or use the checkbox in the grey bulk row to select every row.
- **Bulk fill.** With rows selected:
  - Typing a number in a bulk **Units** box updates those rows as you type.
  - Picking a type from a bulk **Carton Type** dropdown applies it to those rows. The dropdown then resets so the type can be applied again to a different set of rows.
  - A bulk box flashes red if no rows are selected or the value is not a whole number.
- **Change units.** Type in a row's Units box, or click the up/down icon (top half adds one, bottom half takes one off).
- **Expand a row.** Click the chevron to show the carton's dimensions (height, width, depth in cm, and weight in kg) under each channel.
- **Collapsed label.** When a row is collapsed, its carton type dropdown shows the size folded into the label, for example `BDCM1 - 40cm x 30cm x 60cm 695kg`.
- **Sort by option.** Click the **Option** header. Each click steps through ascending, descending and back to the original order, following the Zendesk Garden sortable header pattern. The highlighted chevron shows the current direction.
- **Collapse the section.** Click the **Carton** heading.

### Standard and non-standard cartons

| | Standard (e.g. BDCM1) | Non-standard (BDCM-NStd, Direct Des, NSTANDARD, Refurb Bxd) |
|---|---|---|
| Dimensions | Filled in from the carton type, read-only | Keyed in for each row and channel |
| Reason | Not asked | Asked when the type requires one (NSTANDARD) |
| On selection | Row stays as it was | Row expands automatically |

Changing a carton type resets that channel's dimensions and reason.

## Data

The sample data sits at the top of the `<script>` block in the HTML file:

- `CARTON_TYPES` lists the carton types with their dimensions and flags. `isNonStandard` makes the dimensions editable, and `reasonRequired` shows the Reason dropdown. The list is ordered by `sortKey`.
- `REASONS` lists the non-standard reasons. Each one is stored by its `value` and shown by its `displayText`.
- `state.rows` holds the starting rows.

## Files

```
Carton Section Prototype — PDS.html   the prototype (HTML, CSS and JavaScript in one file)
assets/chevron-down.svg               dropdown and row chevron, from the Figma file
assets/chevrons-up-down.svg           number stepper icon, from the Figma file
```

## Fonts

The design uses Azo Sans. The page uses it if it is installed and otherwise falls back to the system font, so spacing can differ slightly from the Figma frames.

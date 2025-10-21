# UI Components and Interactions

This app is a single-page designer built with plain HTML, CSS, and jQuery. Components are identified by their DOM structure and classes.

## Neon Preview
- Container: `#neon > #lenon-slide > .neon#move-neon`
- Content: `.neon .shadow` shows the live text preview. Style is controlled via classes like `shadow-pink` and dynamic class `shadow-<name>`.
- Behavior:
  - Text updates from `#content` input.
  - Font family and size set via `.font-action` clicks.
  - Image download via `#downloadImage` using `html2canvas`.

## Text Editor
- Container: `#text` tab > `#editor`
- Inputs: hidden fields `#italic`, `#bold`, `#color`, `#size`, `#isBorder`, `#isBackground`, `#font`, and textarea `#content`.
- Behavior: The textarea drives the neon text preview.

## Font Selector
- Tab: `#fontt`
- Items: `<a class="font-action" data-name ... data-size ... data-value ...>`
- Behavior: Click to apply the font to the preview and mark current selection.

## Color Selector
- Tab: `#colorr`
- Items: `<p class="btn-action ..." data-name ... data-value ... data-cname ...>` inside `<li data-image="...">`
- Behavior:
  - Applies neon color style by toggling `shadow-<name>` on preview.
  - Highlights current selection and updates sample image `.img-color-current`.

## Size and Location Selectors
- Size: elements with class `.size-box` within `#size_table` (expects `data-size` and `data-price`).
- Location: radio-like items with class `.custom-radio` within `#locationGr` (expects `data-price`).
- Behavior: Clicking recalculates total using `totalDesign()`.

## Total Summary
- Elements:
  - Hidden/visible input `#totalPrice` for raw numeric total.
  - `.total_sel_price` shows formatted total or "Liên hệ" for special size code `xx`.

## Actions
- `#submitQuote`: builds a composed message and triggers a Blogger contact form submission.
- `#downloadImage`: generates and downloads a PNG of the preview.
- `.toggle-title`: collapses/expands adjacent content.

## Accessibility and Keyboard
- Flipster plugin binds left/right keys when used (if initialized). Core UI relies on standard focus and click events.

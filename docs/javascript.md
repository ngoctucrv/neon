# Public JavaScript APIs

This app exposes behavior through DOM events and a few globally defined functions inside `js/main.js`. There is no module system; functions are attached to the global scope by simple `function` declarations.

## Global Functions

### `getQuote()`
Toggles the quote form visibility.

- Source: `js/main.js`
- Signature: `function getQuote(): void`
- Behavior: Toggles the element `#form-sent-quote` using jQuery `fadeToggle(300)`.
- Returns: `void`

Example:
```html
<button onclick="getQuote()">Toggle Quote</button>
```

### `printErrorMsg(msg)`
Displays a list of validation errors.

- Source: `js/main.js`
- Signature: `function printErrorMsg(msg: Record<string, string|string[]>): void`
- Behavior: Clears `.print-error-msg ul`, shows `.print-error-msg`, and appends each error as an `<li>`.
- Returns: `void`

Example:
```js
printErrorMsg({ name: "Name is required", phone: "Phone is invalid" })
```

### `totalDesign()`
Computes and renders total price based on selected size and location.

- Source: `js/main.js`
- Signature: `function totalDesign(): void`
- Reads:
  - `#size_table .active` data attributes: `data-size`, `data-price`
  - `#locationGr .selected` data attribute: `data-price`
- Writes:
  - Sets `#totalPrice` value
  - Updates `.total_sel_price` with formatted currency
- Returns: `void`

Example:
```js
$(".size-box").on("click", function(){
  $(".size-box").removeClass("active");
  $(this).addClass("active");
  totalDesign();
});
```

### `formatMoney(num)`
Utility to format integers with thousands separators using dots.

- Source: `js/main.js`
- Signature: `function formatMoney(num: number|string): string`
- Behavior: Converts to string and inserts dots using regex.

Example:
```js
formatMoney(1234567) // "1.234.567"
```

## Event-Driven APIs

The app relies on jQuery events. Hook into these to integrate or extend behavior:

### Submit Quote (`#submitQuote` click)
Collects user inputs, populates hidden Blogger contact form fields, and triggers form submission.

- Selector: `#submitQuote`
- Source: `js/main.js`
- Flow:
  1. Reads `#name`, `#phone`, `.main_radio` selected `data-value`, `#size_table .active` `data-size`, `#content`.
  2. Reads selected font and color from `#fontt a.current` and `#colorr p.current`.
  3. Builds a multi-line string and populates inputs `#ContactForm1_*`.
  4. Clicks `#ContactForm1_contact-form-submit` after 500ms.

Example:
```js
$("#submitQuote").trigger("click");
```

### Color Picker (`#colorr ul li` click)
Updates the sample color image based on the selected color swatch.

- Selector: `#colorr ul li`
- Sets `.img-color-current` `src` to a CDN path built from the swatch `data-image`.

### Content Input (`#content` input/propertychange)
Renders live text in the neon preview with line breaks preserved.

- Selector: `#content`
- Writes: `$(".neon .shadow").html(...)`

### Location Selection (`.custom-radio` click)
Updates radio selection state and recalculates total.

- Selector: `.custom-radio`
- Calls: `totalDesign()`

### Size Selection (`.size-box` click)
Updates active size and recalculates total.

- Selector: `.size-box`
- Calls: `totalDesign()`

### Accordion Toggle (`.toggle-title` click)
Toggles visibility of the next sibling section and toggles icon classes.

- Selector: `.toggle-title`

### Color Style Buttons (`.btn-action` click)
Sets the neon text style/color by class and highlights the selected button.

- Selector: `.btn-action`
- Writes: class `shadow-<name>` on `.neon .shadow`, sets `#color`, toggles `.current` state, colors the `<span>`.

### Font Selector (`.font-action` click)
Sets font family and size on the neon text preview.

- Selector: `.font-action`
- Writes: `#font`, `.neon .shadow` CSS `font-family` and `font-size`
- Scrolls to top for immediate preview.

### Download Image (`#downloadImage` click)
Captures the preview as a PNG using `html2canvas` and triggers a download.

- Selector: `#downloadImage`
- Library: `html2canvas`
- Filename: `neon-<UNIX_TIMESTAMP>.png`

Example:
```js
$("#downloadImage").trigger("click");
```

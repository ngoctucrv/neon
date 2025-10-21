# Third-Party Libraries

## html2canvas
- File: `js/html2canvas.min.js`
- Purpose: Renders DOM nodes to a canvas, enabling image export of the neon preview.
- Usage in this app:
  ```js
  html2canvas($('#neon')[0]).then(function(canvas) {
    var image = canvas.toDataURL();
    var link = document.createElement('a');
    link.download = 'neon-' + Math.floor(Date.now() / 1000) + '.png';
    link.href = image;
    link.target = '_blank';
    document.body.appendChild(link);
    link.click();
  });
  ```
- Notes: Ensure the target element is fully visible and styled as desired. Cross-origin images must allow CORS to render.

## jQuery.Flipster (v1.1.5)
- File: `js/jquery-flipster.js`
- Purpose: 3D coverflow-style carousel for items (e.g., background slides).
- Initialization example:
  ```js
  // HTML: <div id="coverflow"> <ul> <li>...</li> ... </ul> </div>
  var coverflow = $('#coverflow').flipster({
    style: 'coverflow',
    start: 'center',
    spacing: -0.6,
    loop: false,
    click: true,
    keyboard: true,
    scrollwheel: true,
    nav: false,
    buttons: false
  });
  ```
- Instance methods (via plugin data "methods"):
  - `jump(target|'next'|'prev'|index)`
  - `next()`
  - `prev()`
  - `play(intervalMs)`
  - `stop()`
  - `pause()`
  - `index()` reindexes DOM and wires events

- Options (subset):
  - `itemContainer` (default `ul`), `itemSelector` (default `li`)
  - `start` (`'center'` or index)
  - `fadeIn`, `loop`, `autoplay`, `pauseOnHover`
  - `style` (`'coverflow'` etc.), `spacing`
  - `click`, `keyboard`, `scrollwheel`, `touch`
  - `nav`, `buttons`, `buttonPrev`, `buttonNext`
  - `onItemSwitch` callback

- Notes:
  - The current project has commented-out Flipster usage in `js/main.js`. You can enable it by initializing on a `#coverflow` element and binding to its events.

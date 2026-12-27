# rex-html

Build clickable HTML interfaces for [Rex](https://www.superlogical.com/rex) terminal panes in Blood. Blood Browser renders transparent PNGs. The Blood runtime handles terminal input, hit testing, resizing and cached image placement through the Kitty graphics protocol.

![The interactive color palette, with a turquoise swatch selected](examples/palette.png)

## Try it

Use Blood 0.0.25, the `blood-browser` executable (tested with 0.1.3), and a Rex terminal with Kitty graphics and SGR mouse support. Run these commands from the checkout.

```sh
blood pkg fetch
blood build -o rex-html
./rex-html demo
```

Click a swatch, scroll or press **J/K** or the arrow keys to change the selection. **T** and **Enter** switch palettes. **Q** exits and prints the selected hex color. The demo is designed for a dark terminal.

Preview a trusted, self-contained HTML file or save a PNG without opening a terminal.

```sh
./rex-html examples/hello.html
./rex-html examples/hello.html -o hello.png
```

Set `REX_HTML_BROWSER` to an absolute executable path if Blood Browser is unavailable on the pane's PATH.

## Build an app

[palette.blood](palette.blood) is a complete example. A Blood value holds your app state. The render function returns a `Page` with HTML and optional clickable rectangles in CSS pixels. The handler updates state using the action string. Here is a minimal pair of callbacks in the same package.

```blood
namespace rexhtml

pub fn counter(n: u64) -> Page {
    Page {
        html: "<body style='margin:0'><button style='width:300px;height:120px;font-size:44px'>Count: $n</button></body>"
        regions: [Region { x: 0, y: 0, w: 300, h: 120, action: "increment" }]
    }
}

pub fn increment(mut n: u64, move event: str) {
    if event == "increment" || event == "enter" { n += 1 }
}
```

In the provider block in [main.blood](main.blood), initialize `let count = 0u64` and call `run(mut count, counter, increment)`. Programs using the package from a separate Blood project can use `rexhtml.run` with the same callbacks and the terminal FFI grant. The caller provides the host services.

- The viewport defaults to 1200 × 720. Set `Page.width` and `Page.height` for another size. Terminal sizing assumes cells roughly twice as tall as wide and caps the display at 120 columns.
- Regions overlap in registration order. The last matching region wins. Mouse coordinates have terminal-cell precision.
- Actions include printable ASCII, `enter`, `left`, `right`, `up`, `down`, `scroll_up`, `scroll_down` and region names. Lowercase `q` and Ctrl-C exit.
- Each new HTML frame runs Blood Browser once. The last eight inserted frames stay cached in the terminal. The next frame uploads before a synchronized placement swap.
- Static HTML previews have no live DOM or JavaScript. Put event logic in Blood. Use small documents because the markup travels in a command-line argument. Avoid secrets and untrusted input. External resources referenced by a document may load.

## Check the project

```sh
blood check
blood lint
blood test
```
